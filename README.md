![A red Tapsilat payment card melting into drips of blood over a dark pool](.github/hero.webp)

# tapsilat-blood

A Tapsilat API client for the [Blood](https://blood-lang.org) language: orders, payments, refunds, installments, subscriptions, saved cards, Tapsilat Elements, marketplace sellers and payouts, car loans and signed callbacks. It covers every method of [tapsilat-go](https://github.com/tapsilat/tapsilat-go).

> **Not for production yet.** Blood is pre-alpha: each release can break the last one, and its TLS and cryptography are unaudited, including the bindings to AWS-LC used below. Try this package with a test organization, and use one of the other Tapsilat SDKs for real payments.

It needs Blood 0.0.28 on macOS arm64 or Linux x86-64. Linux also needs Clang 16 or later.

## Install

Blood has no package registry, so packages are added from Git:

```bash
blood pkg add github:tapsilat/tapsilat-blood@v0.1.0 --name tapsilat
```

Blood asks you to approve what each package may access before it changes anything. This `package.blood` has everything a program needs to call the API, so you can also copy it and run `blood pkg lock`:

```blood
Package {
    name: "shop"
    entry: "shop.main"
    toolchain: "0.0.28"
    deps: [
        Dep {
            name: "tapsilat"
            source: .Git { url: "https://github.com/tapsilat/tapsilat-blood.git", tag: "v0.1.0" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "crypto.awslc", source: .Blood, allow_ffi: true }
        Dep { name: "tls.awslc", source: .Blood, caps: [.Fs, .Random], allow_ffi: true }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

The long lists come from Blood's own `http` package. This one only builds requests and reads answers.

## Create an order

```blood
namespace shop

pub fn main() -> u8 {
    provide { http.Client.Host, crypto.awslc.Sys, crypto.awslc.Live, tls.awslc.Sys, tls.awslc.Live } {
        let token = std.sys.Env.var("TAPSILAT_TOKEN") ?? ""
        let order = pay(tapsilat.Client.new(token)) catch {
            err => {
                std.sys.Stdio.eprintln("$err")
                return 1
            },
        }
        // Send the buyer to this page.
        std.sys.Stdio.eprintln(order.checkout_url ?? "")
        0
    }
}

fn pay(client: tapsilat.Client) -> tapsilat.OrderResponse needs { http.Client } fails { tapsilat.Error } {
    client.create_order(tapsilat.Order {
        locale: "tr"
        amount: 149.99
        currency: "TRY"
        buyer: .Some(tapsilat.OrderBuyer { name: "Ada", surname: "Yılmaz", email: "ada@example.com" })
    })?
}
```

`main` picks the HTTP and TLS layers once; everything else only declares `needs { http.Client }`.

- `Client.with_base_url(url, token)` calls another base URL, which includes the version, such as `https://panel.tapsilat.dev/api/v1`. `http.Client.Host` refuses plain `http://`. Marketplace methods switch to `/api/v2` themselves.
- A call may take 30 seconds. `client.with_timeout(http.ClientTimeout { total_ms: 10_000 })` changes that.
- The token prints as `<REDACTED>`. So does the client secret of an Elements session.

[examples](examples) has three programs: `settings` (read-only, a safe way to check a token), `create_order` and `verify_webhook`.

```bash
blood run examples.settings.main
```

## Requests and answers

Fields such as an order's `amount` have no default, so leaving one out doesn't compile. Every field of an answer is an `Option`, so a field the API leaves out is `.None` instead of an error. Amounts are `f64` in requests, and `str` where the API returns them as text. Answers without a fixed shape, such as the rows of an order list, are `std.json.Value`.

Money can move even when an answer never arrives. Give each order its own `conversation_id`, and after a timeout look it up with `get_order_by_conversation_id` before you create or charge it again. The client never retries or follows redirects on its own; add Blood's `http.Client.Retry` layer if you want retries.

## Errors

```blood
fn status(client: tapsilat.Client, reference_id: str) -> str needs { http.Client } {
    let answer = client.get_order_status(reference_id) catch {
        tapsilat.Error.Api { error } => return "refused: ${error.status_code} ${error.code} ${error.message}",
        tapsilat.Error.Http { error } => return "not reached: $error",
        other => return "$other",
    }
    answer.status ?? "unknown"
}
```

| Error | When |
|---|---|
| `Api` | The API answered with a status of 400 or more, or with a web page. `error` has `status_code`, `code`, `message`, `errors`, `retryable` and `raw_body` |
| `Http` | The request got no answer: connection, TLS, timeout, or a token that can't be a header |
| `Decode` | The answer isn't the JSON the method expects. `body` has the text |
| `Validation` | A value was refused before anything was sent, such as a phone number |
| `OrderIdNotFound` | `get_order_id` found no matching order |

## Callbacks

Tapsilat signs every callback with the webhook secret from the panel's callback settings, in the `Tapsilat-Signature` header. Check the raw body before you decode it:

```blood
fn handle(body: [u8], signature: str, secret: str) -> bool
    needs { crypto.Crypto, std.sys.Clock } fails { crypto.Error, tapsilat.BadWebhookPayload }
{
    if !tapsilat.verify_webhook(body, signature, secret)? { return false }
    let event = tapsilat.WebhookEvent.parse(body)?
    let paid = if event.status() is .Some(status) { status.is_paid() } else { false }
    if paid { fulfil(event.reference_id() ?? "") }
    true
}
```

Add `Dep { name: "crypto", source: .Blood }` for this. A timestamp more than 5 minutes from the clock is refused, so a captured callback can't be replayed. `verify_webhook_at` takes another tolerance and time.

## Order status

Use the helpers instead of comparing numbers. `OrderStatus.from_code(3)` and `OrderStatus.parse("Paid")` give an `Option<OrderStatus>`:

| Helper | True for |
|---|---|
| `is_paid` | Settled: Paid, Completed, or Sub merchant payment approved |
| `is_direct_captured` | A normal card capture: Paid or Completed |
| `is_marketplace_captured` | The buyer's payment is captured, whatever the sellers' payout state is |
| `is_failed` | Cancelled, fraud, rejected, failure, expired or terminated |
| `is_refunded` | Refunded, fully or partly |

## Fraud screening

`fraud_metadata` adds the `fraud.` prefix that card screening reads, and `fraud_item_data` holds one basket item's own data. While `get_order_status` returns `FRAUD_REVIEW_PENDING`, payments are refused. `FRAUD_REVIEW_APPROVED` allows one more attempt with the same card, customer, amount and metadata.

## Tests without a network

```blood
test "pay creates an order" {
    provide { http.Client.Stub(.empty()) } {
        http.ClientStubCtrl.on_post("/api/v1/order/create", 200, r#"{"order_id":"o-1"}"#)
        assert pay(tapsilat.Client.new("test-token"))?.order_id == .Some("o-1")
    }
}
```

## Methods

All are methods of `Client`. `blood show --docs tapsilat.Client.create_order` prints one of them.

| Area | Methods |
|---|---|
| [Orders](src/orders.blood) | `create_order`, `get_order`, `get_order_by_conversation_id`, `get_orders`, `get_order_list`, `get_order_list_with_filter`, `get_order_submerchants`, `get_checkout_url`, `get_order_status`, `get_order_payment_details`, `get_order_payment_details_by_conversation_id`, `get_order_transactions`, `get_order_id`, `order_terminate`, `order_manual_callback`, `order_related_update` |
| [Payments](src/payments.blood) | `get_order_payments`, `charge_order`, `cancel_order`, `refund_order`, `refund_all_order`, `add_order_oip` |
| [Payment terms](src/terms.blood) | `get_order_term`, `create_order_term`, `update_order_term`, `delete_order_term`, `refund_order_term` |
| [Subscriptions](src/subscriptions.blood) | `create_subscription`, `get_subscription`, `list_subscriptions`, `cancel_subscription`, `redirect_subscription` |
| [Saved cards](src/cards.blood) | `tokenize_card`, `list_saved_cards`, `delete_saved_card` |
| [Installments](src/installments.blood) | `get_card_installments`, `get_installment_table` |
| [Elements](src/elements.blood) | `create_elements_session`, `get_elements_session`, `cancel_elements_session` |
| [Organization](src/organization.blood) | `get_organization_settings`, `get_organization_currencies`, `list_organization_currency_presets`, `create_organization_currency`, `create_organization_user`, `create_organization_user_token`, `currency_ids`, `resolve_currency_id` |
| [Submerchants](src/submerchants.blood) | `create_submerchant`, `get_submerchant`, `list_submerchants`, `update_submerchant`, `delete_submerchant`, `get_suborganizations`, `get_suborganization`, `get_suborganization_detail`, `get_suborganization_by_submerchant`, `get_submerchant_by_suborganization`, `approve_submerchant_payment`, `disapprove_submerchant_payment`, `update_submerchant_payment_item`, `record_submerchant_payout_event` |
| [VPOS](src/vpos.blood) | `list_vpos`, `list_vpos_with_filter`, `create_vpos`, `get_vpos`, `update_vpos`, `delete_vpos`, `list_vpos_acquirers`, `list_card_schemes`, `list_vpos_acquirer_templates`, `list_vpos_submerchants`, `create_vpos_submerchant`, `get_vpos_submerchant`, `update_vpos_submerchant`, `delete_vpos_submerchant` |
| [Car loans](src/car_loan.blood) | `car_loan_providers`, `car_loan_check_limit`, `car_loan_payment_plan`, `car_loan_apply`, `car_loan_status` |
| [Marketplace sellers](src/marketplace.blood) | `create_marketplace_submerchant`, `list_marketplace_submerchants`, `list_marketplace_submerchants_by_external_id`, `get_marketplace_submerchant`, `update_marketplace_submerchant`, `get_marketplace_seller_contracts`, `get_marketplace_seller_accounts`, `run_marketplace_seller_account_action` |
| [Marketplace payouts](src/payouts.blood) | `list_marketplace_payouts`, `get_marketplace_payout`, `approve_marketplace_payouts`, `run_marketplace_payout_operation`, `get_marketplace_payout_operation`, `reconcile_marketplace_payout_operation`, `retry_marketplace_payout_operation`, `get_marketplace_approval_settings`, `update_marketplace_approval_settings`, `list_marketplace_approval_policies`, `get_marketplace_approval_policy`, `create_marketplace_approval_policy`, `update_marketplace_approval_policy`, `delete_marketplace_approval_policy`, `list_marketplace_release_policies`, `get_marketplace_release_policy`, `create_marketplace_release_policy`, `update_marketplace_release_policy`, `delete_marketplace_release_policy` |

Other functions: `verify_webhook`, `verify_webhook_at`, `fraud_metadata`, `fraud_item_data`, `parse_installments`, `clean_gsm_number`.

## Coming from tapsilat-go

Names are the Go names in snake_case, and requests are the same. What differs:

- `resolve_currency_id` looks a unit up on every call. To resolve several, keep the map from `currency_ids()`.
- Fields the API ignores or never returns are left out, for example `OrderDetail.submerchants` and `SubscriptionCreateRequest.payment_date`.
- `OrderPaymentTermCreateDTO`, `OrderPaymentTermUpdateDTO` and `OrderPaymentTermDTO` are `OrderTermCreateRequest`, `OrderTermUpdateRequest` and `OrderPaymentTermDetail`. The Go struct `OrderStatus` is `OrderStatusResponse`.

## Development

```bash
blood check
blood lint
blood test
```

The tests need no network or token.

## License

[Apache-2.0](LICENSE)
