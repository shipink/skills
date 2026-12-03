# Shipink API flows

Request bodies here are minimal. The full schemas are in https://docs.shipink.io/openapi.yaml.

## 1. Token

```http
POST /token
Content-Type: application/json

{ "username": "user@example.com", "password": "..." }
```

The response contains `access_token`, `refresh_token`, `expires_in` and `token_type: "Bearer"`. Refresh it like this:

```json
{ "refresh_token": "..." }
```

## 2. Sender address (warehouse)

`GET /warehouses` gives you the warehouse `id`. Store it in config. A one-off setup is enough for most integrations.

## 3. Order

```http
POST /orders
{
  "customer": {
    "name": "Ali Yılmaz",
    "email": { "main": "ali@example.com" },
    "phone": { "main": "905321234567" },
    "address": {
      "street": "Örnek Sokak No:1",
      "city": "Maltepe",
      "state": "İstanbul",
      "zip": "34857",
      "country_code": "TR"
    }
  },
  "items": [{ "name": "T-Shirt", "quantity": 2, "price": 299.90 }],
  "currency": "TRY",
  "price": 599.80,
  "payment": { "method": "credit-card", "status": "completed" }
}
```

Keep the returned `id` as `order_id`. For international shipments, add `hs_code` and `origin` to the items. Customs needs them.

## 4. Rates

```http
POST /rates
{
  "warehouse_id": "96bfcda0-...",
  "recipient": [{ "city": "Maltepe", "state": "İstanbul", "zip": "34857", "country_code": "TR" }],
  "packages": [{ "weight": 1, "weight_unit": "kg", "height": 10, "length": 20, "width": 15, "dimension_unit": "cm" }],
  "payment_type": ["Sender"]
}
```

`recipient` is an array. `data[]` is the list of rates. Pick one rate and carry these fields forward:

- `carrier_service.id` → `carrier_service_id`
- `carrier_account_id`
- `carrier_service.provider`. When it is `shipink` you also need a `card_id`.
- Skip rates with `price` 0, because there is no price for that route.
- `cheapest` and `fastest` flags are precomputed.

## 5. Shipment

```http
POST /shipments
X-Language: tr
{
  "direction": "outgoing",
  "order_id": "Nc220IyHvpV_",
  "carrier_service_id": "hepsijet_standart",
  "carrier_account_id": "4a2e8c1f-...",
  "warehouse_id": "96bfcda0-...",
  "card_id": "a1b2c3d4-...",
  "packages": [{ "weight": 1, "weight_unit": "kg", "height": 10, "length": 20, "width": 15, "dimension_unit": "cm" }]
}
```

- `card_id` comes from `GET /cards` (the card with `default: true`). Send it only for `provider: shipink` rates.
- For cash on delivery, add `"payment": { "type": "CODCash", "amount": 599.80, "currency": "TRY" }`.
- To attach an e-invoice, add `"sales_invoice": { "no": "...", "date": "...", "url": "..." }`.
- The call can take up to 45 s. See `errors.md` before you add retries.

From the response, store these fields:

- `id`, needed to cancel the shipment and look it up again
- `tracking.id` / `tracking.url`
- `document.labels[0].pdf` (also `png`, `zpl` for thermal printers). The link returns 404 until `process` is `ready`: poll `GET /shipments/{id}` or retry the download with a short backoff.
- `rate.estimated_price`. Later `rate.actual_price` arrives with the price the carrier measured, both excluding VAT.

## 6. Tracking

`GET /trackings/{tracking_id}` takes the `tracking.id` stored from the shipment (not the carrier's tracking number). Inside the envelope, `data` holds:

- `status`: the current status, an object `{code, detail, message, location, date, carrier: {code, detail, message}}`. Branch on `status.code`. `carrier` is the carrier's raw status, for display only.
- `history[]`: earlier statuses, same shape.
- `direction` (`outgoing` / `incoming`), `carrier.shipment_id` (the carrier's tracking number), `carrier.tracking_url`.

Status codes (hyphens, not underscores):

| `code` | Meaning |
|---|---|
| `pending` | Created, not yet handed to the carrier |
| `in-transit` | Handed to the carrier, in transit |
| `in-delivery` | Out for delivery |
| `delayed` | Delivery attempt failed or waiting at a branch; delivery continues |
| `delivered` | Delivered (final) |
| `undelivered` | Lost or cannot be delivered to either party (final) |
| `returned` | Returned to the sender (final) |
| `canceled` | Shipment canceled (final) |
| `unknown` | Carrier status not mapped yet; keep polling |

A return shipment (`direction: incoming`) that cannot be delivered ends as `undelivered`, not `returned`.

## Webhooks

Instead of polling, the customer can enter a URL under Settings → Notifications → Webhook in the panel (Pro plan and above) and pick the events: `in-transit`, `in-delivery`, `delivered`, `delayed`. The plan is taken from when the shipment was created. Shipink then sends a `POST` with a JSON body. The body is **not** wrapped in the envelope:

```json
{
  "event": "tracking_status_changed",
  "id": "track_abc123",
  "order_id": "ord_7f3c2a",
  "shipment_id": "shp_91d0e4",
  "carrier_shipment_id": "507855220681824288",
  "user_id": "usr_12de71c5",
  "direction": "outgoing",
  "tracking": {
    "id": "track_abc123",
    "url": "https://kargo.aras.com.tr/track/507855220681824288",
    "status": "in-transit",
    "previous_status": "pending",
    "detail": "",
    "location": "Ankara",
    "message": "Kargo transfer merkezinde",
    "event_time": "2026-12-03T08:30:00Z",
    "carrier": { "id": "aras", "code": "2", "detail": "Transfer merkezinde", "message": "Kargo transfer merkezinde" }
  },
  "sales_channel": { "name": "Shopify", "id": "shopify", "order_number": "#1042", "url": "https://magaza.myshopify.com", "logo": "https://..." },
  "desi": 3,
  "weight": 2.5,
  "price": 89.9,
  "currency": "TRY",
  "timestamp": "2026-12-03T08:31:02Z"
}
```

- Match it to your order with `order_id` / `shipment_id`. `sales_channel` is always present; its fields are empty strings for orders without a sales channel.
- **Signature:** if the customer set a signing secret, the request carries `X-Shipink-Signature: sha256=<hex HMAC-SHA256 of the raw body>`. Compute it over the raw bytes before parsing and compare in constant time.
- **Delivery:** 10 s timeout, up to 3 attempts. Network errors, `5xx` and `429` are retried; any other `4xx` stops delivery. Answer `2xx` quickly and do the work afterwards.
- Delivery is at most a few attempts, so a missed event is possible: poll `GET /trackings/{tracking_id}` for shipments that stay quiet too long.

## Cancel and returns

- Cancel: `DELETE /shipments/{shipment_id}`.
- Return label: `POST /shipments` with `"direction": "incoming"`. If nobody hands in a parcel within 7 days, it is cancelled automatically and refunded on Shipink agreements.

## Lookups

| Need | Endpoint |
|---|---|
| Carriers in the system | `GET /carriers` |
| Services per carrier | `GET /carrier-services` |
| The customer's linked accounts + COD flags | `GET /carrier-accounts` |
| Payment cards | `GET /cards` |
| Saved recipients | `GET /addresses` |
