# Diagram flows and code paths

This guide maps each diagram in `docs/diagrams/` to the implementation files and functions that carry out its steps.

**Path convention:** code paths shown below are relative to the `assignment-1/` project root. Click a path to open that file. Mermaid diagrams describe the intended behavior; the code is the implementation.

## 1. Main customer flow (flows/flow-main-v1.mmd)

Diagram: [flow-main-v1.mmd](./flows/flow-main-v1.mmd) · [rendered SVG](./flows/flow-main-v1.svg)

```mermaid
flowchart TD
    A([Mở app]) --> B[Xem menu]
    B --> C[Chọn sản phẩm]
    C --> D[Chọn size và topping]
    D --> E[Thêm vào giỏ hàng]
    E --> F[Xem giỏ và tổng tiền]
    F --> G{Đã đăng nhập?}
    G -- Chưa --> H[Đăng nhập]
    H --> I[Thanh toán]
    G -- Rồi --> I
    I --> J{Thanh toán thành công?}
    J -- Có --> K[Xác nhận đơn: mã đơn, PAID]
    J -- Không --> L[PAYMENT_FAILED; giỏ được giữ]
    L -. Thử lại với key mới .-> I
    K --> M([Nhận đồ uống])
    E -. Mua thêm .-> C
```

| Diagram step | Relative file path and function | What it does |
| --- | --- | --- |
| Open app / view menu | [`apps/web/src/app/page.tsx`](../../apps/web/src/app/page.tsx) — `HomePage`; [`apps/web/src/features/menu/menu-page.tsx`](../../apps/web/src/features/menu/menu-page.tsx) — `MenuPage`, `fetchProducts` | Shows the menu and loads products. |
| Load menu data | [`apps/web/src/lib/api.ts`](../../apps/web/src/lib/api.ts) — `apiClient.getProducts`; [`apps/api/src/modules/products/products.controller.ts`](../../apps/api/src/modules/products/products.controller.ts) — `ProductsController.list`; [`apps/api/src/modules/products/products.service.ts`](../../apps/api/src/modules/products/products.service.ts) — `ProductsService.list` | Requests and returns the product list. |
| Select a product, size, and toppings | [`apps/web/src/app/products/[id]/page.tsx`](../../apps/web/src/app/products/%5Bid%5D/page.tsx) — `ProductDetailContent`, `load`, `toggleTopping`, `handleAddToCart`; same API files above — `ProductsController.findOne`, `ProductsService.findOne` | Loads product details and lets the customer select options. |
| Add item to cart | [`apps/web/src/store/cart.store.ts`](../../apps/web/src/store/cart.store.ts) — `addItem`, `buildCartItemId` | Stores the configured drink and merges matching cart lines. |
| Review cart and totals | [`apps/web/src/app/cart/page.tsx`](../../apps/web/src/app/cart/page.tsx) — `CartPage`, `handleProceedCheckout`; [`apps/web/src/store/cart.store.ts`](../../apps/web/src/store/cart.store.ts) — `getSubtotal`, `getDiscount`, `getTotalPrice` | Displays items and totals, then sends the customer to checkout or login. |
| Sign in when required | [`apps/api/src/modules/auth/auth.controller.ts`](../../apps/api/src/modules/auth/auth.controller.ts) — `AuthController.login`; [`apps/api/src/modules/auth/auth.service.ts`](../../apps/api/src/modules/auth/auth.service.ts) — `AuthService.login` | Authenticates the customer; order creation requires a valid JWT. |
| Create order | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `CheckoutPage`, `createOrderFromCart`; [`apps/web/src/lib/api.ts`](../../apps/web/src/lib/api.ts) — `apiClient.createOrder`; [`apps/api/src/modules/orders/orders.controller.ts`](../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.createOrder`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `OrdersService.create` | Sends cart selections to the API, calculates prices on the server, and creates the order in `PENDING`. |
| Pay and handle a retry | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `handleConfirmPayment`; [`apps/web/src/features/checkout/idempotency-key.ts`](../../apps/web/src/features/checkout/idempotency-key.ts) — `buildIdempotencyKey`; [`apps/api/src/modules/payments/payments.controller.ts`](../../apps/api/src/modules/payments/payments.controller.ts) — `PaymentsController.createPayment`; [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment` | Processes payment; on failure the cart/order are retained and a retry uses a new idempotency key. See the [payment flow](#2-payment-flow). |
| Show confirmation | [`apps/web/src/features/orders/load-order.ts`](../../apps/web/src/features/orders/load-order.ts) — `loadOwnOrder`; [`apps/web/src/app/orders/[id]/confirmation/page.tsx`](../../apps/web/src/app/orders/%5Bid%5D/confirmation/page.tsx) — `OrderConfirmationContent`; [`apps/api/src/modules/orders/orders.controller.ts`](../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.findByCode`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `OrdersService.findByCode` | Loads the signed-in customer's order for the confirmation screen. |

## 2. Payment flow (flows/flow-payment-v1.mmd)

Diagram: [flow-payment-v1.mmd](./flows/flow-payment-v1.mmd) · [rendered SVG](./flows/flow-payment-v1.svg)

```mermaid
flowchart TD
    A[POST /api/payments<br/>with Idempotency-Key] --> B{Key đã tồn tại?}
    B -- Có, cùng body --> C[Trả lại response đã lưu]
    B -- Có, khác body --> D[409 IDEMPOTENCY_CONFLICT]
    B -- Chưa --> E{Order ở PENDING<br/>hoặc PAYMENT_FAILED?}
    E -- Không --> F[409 INVALID_STATE_TRANSITION]
    E -- Có --> G{Còn đủ stock?}
    G -- Không --> H[409 OUT_OF_STOCK<br/>order vẫn PENDING]
    G -- Có --> I[Gọi mock gateway]
    I --> J{Kết quả?}
    J -- Success --> K[Trừ stock, order PAID,<br/>cộng điểm trong cùng transaction]
    K --> L[200 status PAID]
    J -- Fail --> M[Order PAYMENT_FAILED<br/>không trừ stock, không cộng điểm]
    M --> N[200 status PAYMENT_FAILED<br/>retryable: true]
    N -. Retry với Idempotency-Key mới .-> A
```

| Diagram decision/action | Relative file path and function | Result |
| --- | --- | --- |
| Submit payment | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `CheckoutPage.handleConfirmPayment`; [`apps/web/src/lib/api.ts`](../../apps/web/src/lib/api.ts) — `apiClient.payOrder` | Sends the order, method, and `Idempotency-Key`. |
| Check/replay idempotency key | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/payments/payment-hash.ts`](../../apps/api/src/modules/payments/payment-hash.ts) — `hashPaymentRequest` | Same key and same request replays the saved result; same key with a different request returns a conflict. |
| Validate legal payment state | [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `assertTransition`; [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment` | Rejects an order that cannot be paid or retried from its current state. |
| Check/decrement product and topping stock | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/orders/topping-usage.ts`](../../apps/api/src/modules/orders/topping-usage.ts) — `toppingUsage` | On success, updates stock inside the payment transaction. Insufficient stock fails without a partial decrement. |
| Record success or failure | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/payments/loyalty.ts`](../../apps/api/src/modules/payments/loyalty.ts) — `loyaltyPointsFor` | Success sets `PAID`, decrements stock, and awards points. Mock failure sets `PAYMENT_FAILED` without changing stock or points. |
| Retry after failure | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `handleConfirmPayment`; [`apps/web/src/features/checkout/idempotency-key.ts`](../../apps/web/src/features/checkout/idempotency-key.ts) — `buildIdempotencyKey` | Reuses the same order and generates a new idempotency key for the next attempt. |

## 3. Order state machine (flows/flow-order-state-v1.mmd)

Diagram: [flow-order-state-v1.mmd](./flows/flow-order-state-v1.mmd) · [rendered SVG](./flows/flow-order-state-v1.svg)

```mermaid
stateDiagram-v2
    [*] --> PENDING : POST /api/orders
    PENDING --> PAID : thanh toán OK
    PENDING --> PAYMENT_FAILED : thanh toán lỗi
    PAYMENT_FAILED --> PENDING : thử lại (POST /payments, key mới)
    PAID --> PREPARING : barista nhận
    PREPARING --> READY : pha xong
    READY --> COMPLETED : giao khách
    PENDING --> CANCELLED : hủy
    PAYMENT_FAILED --> CANCELLED : hủy
    PAID --> CANCELLED : hủy (trả kho, thu hồi điểm)
    COMPLETED --> [*]
    CANCELLED --> [*]
```

| Diagram edge/group | Relative file path and function | How it is implemented |
| --- | --- | --- |
| Initial order → `PENDING` | [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `OrdersService.create` | Creates each new order in `PENDING`. |
| `PENDING` → `PAID` or `PAYMENT_FAILED`; `PAYMENT_FAILED` → `PENDING` for retry | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `assertTransition` | Payment processing validates these edges; staff cannot set these payment statuses manually. |
| `PAID` → `PREPARING` → `READY` → `COMPLETED` | [`apps/web/src/features/orders/order-transitions.ts`](../../apps/web/src/features/orders/order-transitions.ts) — `nextManualStatuses`; [`apps/web/src/app/admin/page.tsx`](../../apps/web/src/app/admin/page.tsx) — `handleUpdateOrderStatus`; [`apps/api/src/modules/admin/admin.service.ts`](../../apps/api/src/modules/admin/admin.service.ts) — `updateOrderStatus`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `transition` | Admin UI offers legal staff actions; backend validates and saves the selected status. |
| `PENDING`, `PAYMENT_FAILED`, or `PAID` → `CANCELLED` | [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `assertManualTransition`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `transition`, `undoPayment` | Cancellation is validated. Cancelling a paid order also restores stock and reverses the payment/loyalty effects. |
| Reject an illegal edge; keep `COMPLETED` and `CANCELLED` terminal | [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `LEGAL_TRANSITIONS`, `assertTransition`, `assertManualTransition` | The state machine is the backend source of truth for legal transitions. |

## 4. Core ERD (erd/erd-core-v1.mmd)

Diagram: [erd-core-v1.mmd](./erd/erd-core-v1.mmd) · [rendered SVG](./erd/erd-core-v1.svg)

```mermaid
erDiagram
    USER ||--o{ ORDER : "places"
    ORDER ||--o{ ORDER_ITEM : "contains"
    PRODUCT ||--o{ ORDER_ITEM : "appears in"
    ORDER ||--o{ PAYMENT : "attempts"

    USER {
        uuid id PK
        string email UK "unique, lowercase"
        string passwordHash "bcrypt, BCRYPT_ROUNDS"
        int loyaltyPoints "default 0; Task 10d"
        datetime createdAt
        datetime updatedAt
    }

    PRODUCT {
        uuid id PK
        string name
        int price "VND integer; base (size S)"
        string imageUrl
        int stock "default 0; decrement at PAID; Task 10c"
        int version "default 0; optimistic lock"
        datetime createdAt
        datetime updatedAt
    }

    ORDER {
        uuid id PK
        string code UK "BL-YYYY-NNNN; ADR 0004 D3"
        uuid userId FK
        OrderStatus status "default PENDING; 7 values"
        int total "VND integer; server-computed"
        datetime createdAt
        datetime updatedAt
    }

    ORDER_ITEM {
        uuid id PK
        uuid orderId FK
        uuid productId FK
        string size "S | M | L"
        string[] toppingIds "topping ids; String[] on Postgres"
        int qty "1..99"
        int lineTotal "VND integer; server-computed"
    }

    PAYMENT {
        uuid id PK
        uuid orderId FK
        uuid userId FK
        string idempotencyKey "composite unique with userId (Task 10b)"
        string requestHash "Task 10b; same-body vs different-body"
        PaymentMethod method "WALLET | CARD"
        int amount "VND integer"
        PaymentStatus status "SUCCESS | FAILED"
        datetime createdAt
    }
```

The ERD maps to Prisma models in [`apps/api/prisma/schema.prisma`](../../apps/api/prisma/schema.prisma). The ERD does not represent every schema model.

| ERD entity | Schema model | Related code path |
| --- | --- | --- |
| `USER` | `User` | [`apps/api/src/modules/auth/auth.service.ts`](../../apps/api/src/modules/auth/auth.service.ts) — `AuthService.login`; orders/payments use the user's ID. |
| `PRODUCT` | `Product` | [`apps/api/src/modules/products/products.service.ts`](../../apps/api/src/modules/products/products.service.ts) — `list`, `findOne`; [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — stock updates. |
| `ORDER` | `Order` | [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `create`, `listMine`, `findByCode`, `transition`. |
| `ORDER_ITEM` | `OrderItem` | Created by `OrdersService.create`; toppings are represented in the schema by `OrderItemTopping`. |
| `PAYMENT` | `Payment` | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `processPayment`. |

**Schema differences to keep in mind:** the schema also includes `Topping`, `Promotion`, `Cart`, `CartItem`, and `OrderItemTopping`. The ERD shows `OrderItem.toppingIds` rather than the join model, has `updatedAt` fields not present on `User` and `Product` in the schema, and does not show the schema's `REFUNDED` payment status. Use the Prisma schema as the source of truth for the database structure.

## 5. Sprint plan and burndown charts (sprint-plan.md)

Document: [sprint-plan.md](./sprint-plan.md)

The sprint and burndown charts describe task planning and recorded progress, not runtime application behavior. Their data sources and calculation notes are stated in that document, so there is no application function or source file to map.

### Burndown by sprint story points

```mermaid
xychart-beta
    title "Burndown thực tế 3 Sprint (story points còn lại)"
    x-axis ["22/10", "23/10", "24/10", "25/10", "26/10", "27/10", "28/10", "29/10", "30/10", "31/10", "01/11", "02/11", "03/11", "04/11"]
    y-axis "Story points còn lại" 0 --> 18
    line "Lý tưởng" [18, 16.6, 15.2, 13.8, 12.5, 11.1, 9.7, 8.3, 6.9, 5.5, 4.2, 2.8, 1.4, 0]
    line "Sprint 1" [18, 15, 15, 15, 10, 0, 0, 0, 0, 0, 0, 0, 0, 0]
    line "Sprint 2" [18, 18, 18, 18, 18, 13, 5, 5, 0, 0, 0, 0, 0, 0]
    line "Sprint 3" [18, 18, 18, 18, 18, 13, 13, 13, 13, 13, 13, 5, 5, 0]
```

### Burndown by project task count

```mermaid
xychart-beta
    title "Nhiệm vụ còn lại của cả dự án (78 dòng)"
    x-axis ["21/10", "22/10", "23/10", "24/10", "25/10", "26/10", "27/10", "28/10", "29/10", "30/10", "31/10", "02/11", "03/11", "04/11", "07/11"]
    y-axis "Nhiệm vụ còn lại" 0 --> 78
    line [77, 71, 55, 50, 47, 46, 32, 31, 29, 27, 24, 22, 21, 20, 11]
```
