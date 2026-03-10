# ZevPay OpenAPI Specification

OpenAPI 3.1 specification and API collections for the [ZevPay Checkout REST API](https://docs.zevpaycheckout.com).

## Files

| File | Description |
|------|-------------|
| `openapi.yaml` | OpenAPI 3.1 specification |
| `postman-collection.json` | Postman collection (v2.1) |

## OpenAPI Spec

The `openapi.yaml` file is a complete OpenAPI 3.1 specification covering all ZevPay Checkout API endpoints:

- **Checkout Sessions** — Initialize, verify, and manage payment sessions
- **Transfers** — Bank transfers, PayID transfers, bank resolution, fee calculation
- **Invoices** — Create, send, cancel, and track invoices
- **Static PayIDs** — Persistent payment identifiers
- **Dynamic PayIDs** — Temporary payment identifiers with expiry
- **Virtual Accounts** — Temporary bank accounts for receiving payments
- **Wallet** — Wallet management and members

### Usage

Import into any OpenAPI-compatible tool:

- [Swagger Editor](https://editor.swagger.io/) — paste or import the YAML
- [Redocly](https://redocly.com/) — generate API docs
- [Stoplight](https://stoplight.io/) — design and mock APIs

### Validate

```bash
npx @redocly/cli lint openapi.yaml
```

## Postman Collection

Import `postman-collection.json` into [Postman](https://www.postman.com/).

### Setup

1. Import the collection file
2. Set the `secret_key` variable to your ZevPay secret key (`sk_test_*` or `sk_live_*`)
3. Optionally set `base_url` (defaults to `https://api.zevpaycheckout.com`)

### Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `base_url` | `https://api.zevpaycheckout.com` | API base URL |
| `secret_key` | `sk_test_your_key_here` | Your secret API key |
| `public_key` | `pk_test_your_key_here` | Your public API key |

All requests use Bearer token auth with the `secret_key` variable.

## Amounts

All monetary amounts in the API are in **kobo** (minor currency units):

| Naira | Kobo |
|-------|------|
| ₦1 | 100 |
| ₦1,000 | 100,000 |
| ₦10,000 | 1,000,000 |

## License

MIT
