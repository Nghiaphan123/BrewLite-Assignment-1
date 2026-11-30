# ADR 0005 — API Contract Conventions and Endpoint Inventory

- **Status:** Accepted
- **Date:** 2026-10-22
- **Last updated:** 2026-11-30
- **Deciders:** H. Tai, Nghia
- **Related:** [API Contract](../api-contract.md), [ADR 0004](0004-payment-mock-and-order-lifecycle.md), [Architecture](../architecture.md)

## Context

BrewLite is a NestJS API with a Next.js web client. The API surface is spread across controllers under [`apps/api/src/modules/`](../../../apps/api/src/modules/) and a root application controller. The API contract must document the routes that exist in the codebase, not only the original six endpoints from the assignment.

The API uses a single `/api` global prefix, JWT authentication for protected routes, an optional admin role guard, JSON request and response bodies, and a shared exception filter.

## Decision

All file paths in this document are relative to the **`assignment-1` project root**.

### C1 — Base URL and route discovery

The Nest application is started with `app.setGlobalPrefix('api')`. Every route below is therefore relative to:

```text
http://localhost:3001/api
```

The API has no `/api/v1` prefix in the current implementation. Non-breaking additions should remain under `/api`; a future breaking version change should introduce a versioned prefix in a separate decision.

Route ownership is:

| Area | Controller |
|---|---|
| Application root | [`apps/api/src/app.controller.ts`](../../../apps/api/src/app.controller.ts) |
| Authentication | [`apps/api/src/modules/auth/auth.controller.ts`](../../../apps/api/src/modules/auth/auth.controller.ts) |
| Products | [`apps/api/src/modules/products/products.controller.ts`](../../../apps/api/src/modules/products/products.controller.ts) |
| Saved cart | [`apps/api/src/modules/cart/cart.controller.ts`](../../../apps/api/src/modules/cart/cart.controller.ts) |
| Orders | [`apps/api/src/modules/orders/orders.controller.ts`](../../../apps/api/src/modules/orders/orders.controller.ts) |
| Payments | [`apps/api/src/modules/payments/payments.controller.ts`](../../../apps/api/src/modules/payments/payments.controller.ts) |
| Promotions | [`apps/api/src/modules/promotions/promotions.controller.ts`](../../../apps/api/src/modules/promotions/promotions.controller.ts) |
| Administration | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) |

### C2 — Existing endpoint inventory

The following table is the complete route inventory found in the API controllers. There are **27 routes**.

| Method | Full path | Method explanation | Auth setting | Auth explanation | Target file and function |
|---|---|---|---|---|---|
| `GET` | `/api` | Retrieves the root application response. It is not a health-check endpoint. | Public | No JWT guard or admin guard is applied. | [`apps/api/src/app.controller.ts`](../../../apps/api/src/app.controller.ts) — `AppController.getHello()` |
| `GET` | `/api/auth/me` | Retrieves the profile belonging to the currently authenticated user. | JWT | `JwtAuthGuard` validates the bearer token and supplies `req.user.id`. | [`apps/api/src/modules/auth/auth.controller.ts`](../../../apps/api/src/modules/auth/auth.controller.ts) — `AuthController.me()` |
| `PATCH` | `/api/auth/password` | Partially updates the authenticated user's password. | JWT | `JwtAuthGuard` is required; the route changes only the current user's account. | [`apps/api/src/modules/auth/auth.controller.ts`](../../../apps/api/src/modules/auth/auth.controller.ts) — `AuthController.changePassword()` |
| `POST` | `/api/auth/register` | Creates a new user account from the JSON body. | Public | No authentication is required to register. | [`apps/api/src/modules/auth/auth.controller.ts`](../../../apps/api/src/modules/auth/auth.controller.ts) — `AuthController.register()` |
| `POST` | `/api/auth/login` | Authenticates credentials and creates a login response containing an access token. | Public | No existing JWT is required; credentials are validated in the body. | [`apps/api/src/modules/auth/auth.controller.ts`](../../../apps/api/src/modules/auth/auth.controller.ts) — `AuthController.login()` |
| `GET` | `/api/products` | Retrieves the complete product list. | Public | No JWT guard or admin guard is applied. | [`apps/api/src/modules/products/products.controller.ts`](../../../apps/api/src/modules/products/products.controller.ts) — `ProductsController.list()` |
| `GET` | `/api/products/:id` | Retrieves one product identified by `:id`. | Public | No JWT guard or admin guard is applied. | [`apps/api/src/modules/products/products.controller.ts`](../../../apps/api/src/modules/products/products.controller.ts) — `ProductsController.findOne()` |
| `GET` | `/api/cart` | Retrieves the saved cart for the authenticated user. | JWT | `JwtAuthGuard` supplies `req.user.id`; the cart belongs to that user. | [`apps/api/src/modules/cart/cart.controller.ts`](../../../apps/api/src/modules/cart/cart.controller.ts) — `CartController.get()` |
| `PUT` | `/api/cart` | Replaces the authenticated user's entire saved cart. | JWT | `JwtAuthGuard` supplies `req.user.id`; the route cannot target another user's cart. | [`apps/api/src/modules/cart/cart.controller.ts`](../../../apps/api/src/modules/cart/cart.controller.ts) — `CartController.replace()` |
| `POST` | `/api/orders` | Creates a new order for the authenticated user. | JWT | `JwtAuthGuard` is required; the route derives the owner from `req.user.id`. | [`apps/api/src/modules/orders/orders.controller.ts`](../../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.createOrder()` |
| `GET` | `/api/orders/me` | Retrieves all orders belonging to the authenticated user. | JWT | `JwtAuthGuard` supplies `req.user.id`; no cross-user listing is allowed. | [`apps/api/src/modules/orders/orders.controller.ts`](../../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.listMine()` |
| `GET` | `/api/orders/:code` | Retrieves one order using its human-readable `:code`. | JWT | `JwtAuthGuard` is required; the order must belong to `req.user.id`. | [`apps/api/src/modules/orders/orders.controller.ts`](../../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.findByCode()` |
| `POST` | `/api/orders/:id/transition` | Performs a staff order-state transition using `:id` and the `next` body field. | JWT + Admin | `JwtAuthGuard` and `AdminGuard` are both applied at method level. | [`apps/api/src/modules/orders/orders.controller.ts`](../../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.transitionOrder()` |
| `POST` | `/api/payments` | Creates or replays a payment operation for an order. | JWT | `JwtAuthGuard` is required; the order must belong to `req.user.id`. `Idempotency-Key` is also required. | [`apps/api/src/modules/payments/payments.controller.ts`](../../../apps/api/src/modules/payments/payments.controller.ts) — `PaymentsController.createPayment()` |
| `POST` | `/api/promotions/validate` | Calculates a promotion discount from `code` and `subtotal` without mutating data. | Public | No JWT guard or admin guard is applied. | [`apps/api/src/modules/promotions/promotions.controller.ts`](../../../apps/api/src/modules/promotions/promotions.controller.ts) — `PromotionsController.validate()` |
| `GET` | `/api/admin/products` | Retrieves products for the administration interface. | JWT + Admin | `JwtAuthGuard` validates login, then `AdminGuard` requires the admin role. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.listProducts()` |
| `PATCH` | `/api/admin/products/:id/stock` | Partially updates the stock for the product identified by `:id`. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.updateProductStock()` |
| `GET` | `/api/admin/toppings` | Retrieves toppings for the administration interface. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.listToppings()` |
| `PATCH` | `/api/admin/toppings/:id/stock` | Partially updates the stock for the topping identified by `:id`. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.updateToppingStock()` |
| `PATCH` | `/api/admin/toppings/:id/price` | Partially updates the price for the topping identified by `:id`. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.updateToppingPrice()` |
| `GET` | `/api/admin/users` | Retrieves users for administration. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.listUsers()` |
| `PATCH` | `/api/admin/users/:id/block` | Updates the blocked state of the user identified by `:id`. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.setUserBlocked()` |
| `GET` | `/api/admin/promotions` | Retrieves promotions for administration. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.listPromotions()` |
| `POST` | `/api/admin/promotions` | Creates a promotion from the JSON body. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.createPromotion()` |
| `PATCH` | `/api/admin/promotions/:id/active` | Updates whether the promotion identified by `:id` is active. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.setPromotionActive()` |
| `GET` | `/api/admin/orders` | Retrieves orders for the administration interface. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.listOrders()` |
| `PATCH` | `/api/admin/orders/:id/status` | Partially updates the status of the order identified by `:id`. | JWT + Admin | Both JWT and admin-role guards are required by the `AdminController`. | [`apps/api/src/modules/admin/admin.controller.ts`](../../../apps/api/src/modules/admin/admin.controller.ts) — `AdminController.updateOrderStatus()` |

`GET /api/health` is **not implemented** in the current source. The root route is `GET /api`, and it currently returns `"Hello World!"`.

### C3 — Request conventions

- JSON is the request body format. `ValidationPipe({ whitelist: true, transform: true })` applies globally.
- Unknown properties are stripped rather than forwarded.
- Protected routes receive `req.user.id` from the JWT auth guard.
- Admin routes use both `JwtAuthGuard` and `AdminGuard`.
- Path parameters `:id` are database UUIDs unless the route names a different identifier, such as `:code`.
- Route-specific DTO fields are:

| Route | Request shape |
|---|---|
| `POST /api/auth/register` | `name`, `email`, `password` |
| `POST /api/auth/login` | `email`, `password` |
| `PATCH /api/auth/password` | `currentPassword`, `newPassword` |
| `PUT /api/cart` | `items`, `promoCode` |
| `POST /api/orders` | `items`, `promoCode` |
| `POST /api/orders/:id/transition` | `next` |
| `POST /api/payments` | `orderId`, `method` |
| `POST /api/promotions/validate` | `code`, `subtotal` |
| `PATCH /api/admin/products/:id/stock` | `stock` |
| `PATCH /api/admin/toppings/:id/stock` | `stock` |
| `PATCH /api/admin/toppings/:id/price` | `price` |
| `PATCH /api/admin/users/:id/block` | `blocked` |
| `POST /api/admin/promotions` | Promotion fields defined by `CreatePromotionDto` |
| `PATCH /api/admin/promotions/:id/active` | `active` |
| `PATCH /api/admin/orders/:id/status` | `status` |

The payment route also requires the `Idempotency-Key` header.

### C4 — Success response conventions

| Response form | Convention |
|---|---|
| Single resource | Return the resource object directly |
| Collection | Use `{ items: [...], total }` |
| Created resource | Return `201` with the created resource |
| Mutation | Return the mutated resource or a concise result |
| Empty public collection | Return `{ items: [], total: 0 }`, not `404` |

Money is an integer in VND. Timestamps use ISO 8601 UTC strings. Database UUIDs are exposed as `id`; order routes use the immutable human-readable `code` where user-facing URLs are needed.

### C5 — Authentication

Use the standard header:

```http
Authorization: Bearer <jwt>
```

The login response returns the access token and authenticated user. Public routes do not require the header. JWT-protected routes return `401` when the token is missing or invalid. Admin routes require both authentication and the admin role.

### C6 — Idempotency

`POST /api/payments` requires:

```http
Idempotency-Key: <opaque-string-or-uuid>
```

The key is intentionally not required for order creation or any other route. Reusing a key with the same payment request returns the stored payment response. Reusing it with different payment data returns `409`.

### C7 — Error response convention

The global `HttpExceptionFilter` returns the common Nest-style error envelope:

```json
{
  "statusCode": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "details": [
    { "field": "items", "message": "items must not be empty" }
  ]
}
```

Use `details` for field-level validation, and use `code` for stable cases that the frontend must branch on, for example `AUTH_REQUIRED`, `OUT_OF_STOCK`, or `IDEMPOTENCY_CONFLICT`.

| Status | Meaning |
|---|---|
| `200` | Successful read or mutation |
| `201` | Resource created |
| `400` | Validation or malformed request |
| `401` | Missing or invalid JWT |
| `403` | JWT is valid but the role or account state is not allowed |
| `404` | Resource not found or not owned by the caller |
| `409` | Conflict, invalid state transition, or idempotency mismatch |
| `500` | Unexpected server error |

## Consequences

### Positive

- The route inventory is traceable directly to the Nest controllers.
- Public, JWT, and admin boundaries are visible in one place.
- Shared status, authentication, idempotency, money, and error conventions reduce client-side special cases.

### Negative

- The root route is currently a framework demo response (`"Hello World!"`) rather than a health contract.
- Adding or removing a controller route requires updating this ADR and [api-contract.md](../api-contract.md).
- Route inventory alone does not replace DTO and response examples for complex resources.

## Maintenance rule

When a controller or route annotation changes:

1. Update this ADR inventory first.
2. Update the endpoint-specific examples in [api-contract.md](../api-contract.md).
3. Add or update tests and Postman/e2e evidence.
4. Confirm that the implemented method, full path, authentication level, and success status match this document.

## References

- [API Contract](../api-contract.md) — endpoint-specific payload examples
- [ADR 0004](0004-payment-mock-and-order-lifecycle.md) — payment and order lifecycle rules
- [`apps/api/src/main.ts`](../../../apps/api/src/main.ts) — global prefix, validation pipe, CORS, and exception filter
- [`apps/api/src/**/*.controller.ts`](../../../apps/api/src/) — route declarations
