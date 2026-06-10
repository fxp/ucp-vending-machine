# ucp-vending-machine — API Reference

UCP (Universal Commerce Protocol) merchant API for a single vending machine.

- **Production:** `https://ucp-vending-machine.fxp007.workers.dev`
- **Local dev:** `npx wrangler dev` → `http://localhost:8787`

## Conventions

- **Money** is always integer **fen** (1 CNY = 100 fen) in `price_fen` / `amount_fen`; `currency` is ISO 4217 (`CNY`).
- **UCP envelope:** mutating responses carry `{ "ucp": { "version": "1.0" }, ... }` plus a `continue_url` pointing at the next step, so a client can follow the flow without hard-coding paths.
- **IDs:** `cart_<12hex>`, `cs_<12hex>` (checkout), `ord_<12hex>` (order), `tok_<12hex>` (token).
- **Errors:** `{ "error": { "code": "...", "message": "..." } }` with a matching HTTP status.

## Authentication

OAuth 2.0 **client credentials**. Catalog reads and discovery are public; everything else needs a Bearer token.

```
POST /oauth/token
Content-Type: application/x-www-form-urlencoded   (JSON body also accepted)

grant_type=client_credentials&client_id=vending&client_secret=<secret>
```

```json
{ "access_token": "tok_ab12cd34ef56", "token_type": "Bearer", "expires_in": 3600 }
```

Send it as `Authorization: Bearer <access_token>`. Tokens live 1 hour. Default `client_id` is `vending`; the secret comes from the `CLIENT_SECRET` Worker secret (dev default `secret`). Wrong creds → `401 invalid_client`; wrong grant → `400 unsupported_grant_type`.

## Endpoints

🔓 = public · 🔒 = requires Bearer

### Discovery & ops

| Method | Path | | Description |
|---|---|---|---|
| GET | `/.well-known/ucp` | 🔓 | Service discovery: `merchant_id`, `merchant_name`, `currency`, `token_endpoint`, capability URLs |
| GET | `/health` | 🔓 | `{ "status": "ok", "time": "..." }` |
| GET | `/` · `/dashboard` | 🔓 | Operator dashboard (static HTML) |
| GET | `/ws` | 🔓 | WebSocket upgrade — live dashboard stream (Durable Object) |

### Catalog

| Method | Path | | Description |
|---|---|---|---|
| GET | `/catalog` | 🔓 | `{ "products": [...], "count": N }` |
| GET | `/catalog/{id}` | 🔓 | Single product, or `404 not_found` |
| POST | `/catalog` | 🔒 | Create product. Required: `id`, `name`, `price_fen` (number), `lane_id`. Optional: `currency` (def `CNY`), `image_url`, `available` (def `true`), `description` → `201` |
| PUT | `/catalog/{id}` | 🔒 | Partial update → updated product |
| DELETE | `/catalog/{id}` | 🔒 | `{ "deleted": true, "id": "..." }` |

### Purchase flow: cart → checkout → order

**1. Create a cart** — `POST /cart-sessions` 🔒
```json
{ "items": [ { "product_id": "water-500", "qty": 1 } ] }
```
→ `201`
```json
{
  "ucp": { "version": "1.0" },
  "cart_session": {
    "id": "cart_ab12cd34ef56",
    "items": [ { "product_id": "water-500", "name": "...", "qty": 1, "price_fen": 200, "lane_id": "104" } ],
    "total_fen": 200, "currency": "CNY",
    "created_at": "...", "expires_at": "..."
  },
  "continue_url": ".../checkout-sessions"
}
```
Carts expire after 10 minutes. Unknown/unavailable items → `400 product_not_found` / `product_unavailable`.

**2. Create a checkout** — `POST /checkout-sessions` 🔒
```json
{ "cart_id": "cart_ab12cd34ef56" }
```
→ `201` with `checkout_session` (`status: "pending"`, includes a `totals` array) and `continue_url` → `.../complete`. Unknown/expired cart → `404 cart_not_found`.

**3. Trigger dispense** — `POST /checkout-sessions/{id}/complete` 🔒
→ `201`
```json
{
  "ucp": { "version": "1.0" },
  "order": { "id": "ord_...", "status": "accepted", "product_id": "...", "product_name": "...",
             "price_fen": 200, "currency": "CNY", "events": [...], "created_at": "..." },
  "poll_url": ".../orders/ord_...",
  "events_url": ".../orders/ord_.../events"
}
```
Calling twice → `409 already_processed`. Lane `901` → `503 device_unavailable`. If `HARDWARE_GATEWAY_URL` is configured the call is proxied to a real WM800 adapter; otherwise a mock timeline is generated.

**4. Track the order**

| Method | Path | | Description |
|---|---|---|---|
| GET | `/checkout-sessions/{id}` | 🔒 | Current checkout session |
| GET | `/orders/{id}` | 🔒 | Order with computed `status` + `events` so far |
| GET | `/orders/{id}/events` | 🔒 | **SSE** stream (`event: status`, then `event: done`). Needs the Bearer header, so use a fetch-based SSE client (native `EventSource` can't set headers). |

Order status progresses `accepted → door_open → goods_taken → completed` (terminal: `completed` / `failed` / `empty`).

### Mock dispense scenarios (by lane number)

| Lane | Behaviour |
|---|---|
| 100–199 | Normal: accepted 0.3s → door_open 3s → goods_taken 8s → completed 10s |
| 200–299 | Slow: accepted 1s → door_open 10s → goods_taken 25s → completed 27s |
| 900 | Empty: `empty` at 0.5s |
| 901 | Offline: `complete` returns `503 device_unavailable` |

## Data models

```jsonc
Product { id, name, price_fen, currency, lane_id, image_url, available, description }
CartSession { id, items[{product_id,name,qty,price_fen,lane_id}], total_fen, currency, created_at, expires_at }
CheckoutSession { id, cart_id, items, total_fen, currency, status, created_at, order_id, totals[{label,amount_fen,currency}] }
Order { id, checkout_id, lane_id, product_id, product_name, price_fen, currency, status, events, created_at }
```

## Hardware bridge

Set the `HARDWARE_GATEWAY_URL` + `HARDWARE_GATEWAY_TOKEN` Worker secrets to forward `/complete` to a real WM800 UCP adapter. All other endpoints stay in the Worker. See the repo README for details.
