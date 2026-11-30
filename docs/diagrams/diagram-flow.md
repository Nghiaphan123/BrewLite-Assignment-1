# Diagram flows and code paths

This guide maps each diagram in `docs/diagrams/` to the implementation files and functions that carry out its steps.

**Path convention:** code paths shown below are relative to the `assignment-1/` project root. Click a path to open that file. Mermaid diagrams describe the intended behavior; the code is the implementation.

The `-v2` flow diagrams below reflect the current routes and backend behavior. The `-v1` files are retained as earlier snapshots.

## 1. Main customer flow (flows/flow-main-v2.mmd)

Diagram: [flow-main-v2.mmd](./flows/flow-main-v2.mmd) · [rendered SVG](./flows/flow-main-v2.svg)

```mermaid
flowchart TD
    A([Mở ứng dụng tại /]) --> B{Đã đăng nhập?}
    B -- Chưa --> C[Đăng nhập /login]
    B -- Rồi --> D[Xem menu]
    C --> D
    E([Mở trực tiếp /menu]) --> D
    D --> F[Chọn sản phẩm]
    F --> G[Chọn size và topping]
    G --> H[Thêm vào giỏ]
    H --> I[Xem giỏ và tổng tiền]
    I --> J{Đã đăng nhập?}
    J -- Chưa --> K[Đăng nhập /login]
    J -- Rồi --> L[Tạo đơn PENDING]
    K --> L
    L --> M[Thanh toán]
    M --> N{Kết quả thanh toán?}
    N -- Thành công --> O[Xác nhận đơn PAID]
    N -- Thất bại --> P[Giữ giỏ và đơn PAYMENT_FAILED]
    P -. Thử lại cùng đơn, key mới .-> M
    O --> Q([Nhận đồ uống])
    H -. Mua thêm .-> F
```

| Diagram step | Relative file path and function | What it does |
| --- | --- | --- |
| Open app / view menu | [`apps/web/src/app/page.tsx`](../../apps/web/src/app/page.tsx) — `HomePage` sends signed-out users to `/login` and admins to `/admin`; [`apps/web/src/app/menu/page.tsx`](../../apps/web/src/app/menu/page.tsx) exposes the public menu route; [`apps/web/src/features/menu/menu-page.tsx`](../../apps/web/src/features/menu/menu-page.tsx) — `MenuPage`, `fetchProducts` | A customer can enter via the authenticated home route or directly through `/menu`. |
| Load menu data | [`apps/web/src/lib/api.ts`](../../apps/web/src/lib/api.ts) — `apiClient.getProducts`; [`apps/api/src/modules/products/products.controller.ts`](../../apps/api/src/modules/products/products.controller.ts) — `ProductsController.list`; [`apps/api/src/modules/products/products.service.ts`](../../apps/api/src/modules/products/products.service.ts) — `ProductsService.list` | Requests and returns the product list. |
| Select a product, size, and toppings | [`apps/web/src/app/products/[id]/page.tsx`](../../apps/web/src/app/products/%5Bid%5D/page.tsx) — `ProductDetailContent`, `load`, `toggleTopping`, `handleAddToCart`; same API files above — `ProductsController.findOne`, `ProductsService.findOne` | Loads product details and lets the customer select options. |
| Add item to cart | [`apps/web/src/store/cart.store.ts`](../../apps/web/src/store/cart.store.ts) — `addItem`, `buildCartItemId` | Stores the configured drink and merges matching cart lines. |
| Review cart and totals | [`apps/web/src/app/cart/page.tsx`](../../apps/web/src/app/cart/page.tsx) — `CartPage`, `handleProceedCheckout`; [`apps/web/src/store/cart.store.ts`](../../apps/web/src/store/cart.store.ts) — `getSubtotal`, `getDiscount`, `getTotalPrice` | Displays items and totals, then sends the customer to checkout or login. |
| Sign in when required | [`apps/web/src/app/login/page.tsx`](../../apps/web/src/app/login/page.tsx) — `LoginForm.handleLogin`; [`apps/api/src/modules/auth/auth.controller.ts`](../../apps/api/src/modules/auth/auth.controller.ts) — `AuthController.login`; [`apps/api/src/modules/auth/auth.service.ts`](../../apps/api/src/modules/auth/auth.service.ts) — `AuthService.login` | Authenticates the customer; order creation requires a valid JWT. |
| Create order | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `CheckoutPage`, `createOrderFromCart`; [`apps/web/src/lib/api.ts`](../../apps/web/src/lib/api.ts) — `apiClient.createOrder`; [`apps/api/src/modules/orders/orders.controller.ts`](../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.createOrder`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `OrdersService.create` | Sends cart selections to the API, calculates prices on the server, and creates the order in `PENDING`. |
| Pay and handle a retry | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `handleConfirmPayment`; [`apps/web/src/features/checkout/idempotency-key.ts`](../../apps/web/src/features/checkout/idempotency-key.ts) — `buildIdempotencyKey`; [`apps/api/src/modules/payments/payments.controller.ts`](../../apps/api/src/modules/payments/payments.controller.ts) — `PaymentsController.createPayment`; [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment` | Processes payment; on failure the cart/order are retained and a retry uses a new idempotency key. See the [payment flow](#2-payment-flow). |
| Show confirmation | [`apps/web/src/features/orders/load-order.ts`](../../apps/web/src/features/orders/load-order.ts) — `loadOwnOrder`; [`apps/web/src/app/orders/[id]/confirmation/page.tsx`](../../apps/web/src/app/orders/%5Bid%5D/confirmation/page.tsx) — `OrderConfirmationContent`; [`apps/api/src/modules/orders/orders.controller.ts`](../../apps/api/src/modules/orders/orders.controller.ts) — `OrdersController.findByCode`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `OrdersService.findByCode` | Loads the signed-in customer's order for the confirmation screen. |

## 2. Payment flow (flows/flow-payment-v2.mmd)

Diagram: [flow-payment-v2.mmd](./flows/flow-payment-v2.mmd) · [rendered SVG](./flows/flow-payment-v2.svg)

```mermaid
flowchart TD
    A[POST /api/payments<br/>JWT required] --> B{Idempotency-Key present?}
    B -- No --> C[400 IDEMPOTENCY_KEY_REQUIRED]
    B -- Yes --> D{Key đã tồn tại?}
    D -- Có, cùng body --> E[Trả lại response đã lưu]
    D -- Có, khác body --> F[409 IDEMPOTENCY_CONFLICT]
    D -- Chưa --> G[Chọn mock outcome từ<br/>PAYMENT_MOCK_MODE]
    G --> H[Đọc đơn hàng và kiểm tra chủ sở hữu]
    H -- Không tìm thấy / không thuộc caller --> I[404 ORDER_NOT_FOUND]
    H -- Tìm thấy --> J{Order ở PENDING<br/>hoặc PAYMENT_FAILED?}
    J -- Không --> K[409 INVALID_STATE_TRANSITION]
    J -- Có --> L{Mock outcome?}
    L -- Failure --> M[Order PAYMENT_FAILED<br/>không kiểm tra hoặc trừ stock]
    M --> N[200 status PAYMENT_FAILED<br/>retryable: true]
    L -- Success --> O{Còn đủ stock?}
    O -- Không --> P[409 OUT_OF_STOCK<br/>giữ nguyên status hiện tại]
    O -- Có --> Q[Transaction: trừ stock,<br/>cộng điểm và đặt order PAID]
    Q --> R[200 status PAID]
    N -. Retry cùng đơn, Idempotency-Key mới .-> A
```

| Diagram decision/action | Relative file path and function | Result |
| --- | --- | --- |
| Submit payment | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `CheckoutPage.handleConfirmPayment`; [`apps/web/src/lib/api.ts`](../../apps/web/src/lib/api.ts) — `apiClient.payOrder`; [`apps/api/src/modules/payments/payments.controller.ts`](../../apps/api/src/modules/payments/payments.controller.ts) — `PaymentsController.createPayment` | Sends the order, method, and `Idempotency-Key`. |
| Require an idempotency key | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment` | Missing/blank key returns `400 IDEMPOTENCY_KEY_REQUIRED`. |
| Check/replay idempotency key | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/payments/payment-hash.ts`](../../apps/api/src/modules/payments/payment-hash.ts) — `hashPaymentRequest` | Same key and same request replays the saved result; same key with a different request returns a conflict. |
| Load order and verify owner | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment` | Missing order or another user's order returns `404 ORDER_NOT_FOUND`. |
| Validate legal payment state | [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `assertTransition`; [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment` | Rejects an order that cannot be paid or retried from its current state. |
| Choose mock result | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `mockMode`, `isMockSuccess`, `PaymentsService.processPayment`; [`apps/api/src/modules/payments/payments.controller.ts`](../../apps/api/src/modules/payments/payments.controller.ts) — `createPayment` | The HTTP route uses `PAYMENT_MOCK_MODE` (internal `mockMode` is available for service tests); it does not call an external payment gateway. |
| Check/decrement product and topping stock | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/orders/topping-usage.ts`](../../apps/api/src/modules/orders/topping-usage.ts) — `toppingUsage` | Stock is checked only on the mock-success path. Out-of-stock rolls back and preserves the incoming status (`PENDING` or `PAYMENT_FAILED`). |
| Record success or failure | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/payments/loyalty.ts`](../../apps/api/src/modules/payments/loyalty.ts) — `loyaltyPointsFor` | Success sets `PAID`, decrements stock, and awards points in one transaction. Mock failure sets `PAYMENT_FAILED` without checking stock or awarding points. |
| Retry after failure | [`apps/web/src/app/checkout/page.tsx`](../../apps/web/src/app/checkout/page.tsx) — `handleConfirmPayment`; [`apps/web/src/features/checkout/idempotency-key.ts`](../../apps/web/src/features/checkout/idempotency-key.ts) — `buildIdempotencyKey` | Reuses the same order and generates a new idempotency key for the next attempt. |

## 3. Order state machine (flows/flow-order-state-v2.mmd)

Diagram: [flow-order-state-v2.mmd](./flows/flow-order-state-v2.mmd) · [rendered SVG](./flows/flow-order-state-v2.svg)

```mermaid
stateDiagram-v2
    [*] --> PENDING : POST /api/orders (created)
    PENDING --> PAID : thanh toán thành công
    PENDING --> PAYMENT_FAILED : thanh toán lỗi
    PAYMENT_FAILED --> PENDING : thử lại (bước kiểm tra, không ghi DB)
    PAID --> PREPARING : barista nhận
    PREPARING --> READY : pha xong
    READY --> COMPLETED : giao khách
    PENDING --> CANCELLED : hủy
    PAYMENT_FAILED --> CANCELLED : hủy
    PAID --> CANCELLED : hủy (trả kho, thu hồi điểm)
    COMPLETED --> [*]
    CANCELLED --> [*]

    note right of PAYMENT_FAILED
        Retry validates PAYMENT_FAILED -> PENDING -> final outcome.
        Only the final payment status is persisted.
    end note
```

| Diagram edge/group | Relative file path and function | How it is implemented |
| --- | --- | --- |
| Initial order → `PENDING` | [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `OrdersService.create` | Creates each new order in `PENDING`. |
| `PENDING` → `PAID` or `PAYMENT_FAILED` | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `PaymentsService.processPayment`; [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `assertTransition` | The payment transaction selects and persists the final status. |
| `PAYMENT_FAILED` → `PENDING` on retry | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — retry handling in `PaymentsService.processPayment` | This is an in-memory validation step. The service persists only the retry's final status, not intermediate `PENDING`. |
| `PAID` → `PREPARING` → `READY` → `COMPLETED` | [`apps/web/src/features/orders/order-transitions.ts`](../../apps/web/src/features/orders/order-transitions.ts) — `nextManualStatuses`; [`apps/web/src/app/admin/page.tsx`](../../apps/web/src/app/admin/page.tsx) — `handleUpdateOrderStatus`; [`apps/api/src/modules/admin/admin.service.ts`](../../apps/api/src/modules/admin/admin.service.ts) — `updateOrderStatus`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `transition` | Admin UI offers legal staff actions; backend validates and saves the selected status. |
| `PENDING`, `PAYMENT_FAILED`, or `PAID` → `CANCELLED` | [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `assertManualTransition`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `transition`, `undoPayment` | Cancellation is validated. Cancelling a paid order also restores stock and reverses the payment/loyalty effects. |
| Reject an illegal edge; keep `COMPLETED` and `CANCELLED` terminal | [`apps/api/src/modules/orders/order-state-machine.ts`](../../apps/api/src/modules/orders/order-state-machine.ts) — `LEGAL_TRANSITIONS`, `assertTransition`, `assertManualTransition` | The state machine is the backend source of truth for legal transitions. |

## 4. Core ERD (erd/erd-core-v2.mmd)

Diagram: [erd-core-v2.mmd](./erd/erd-core-v2.mmd) · [rendered SVG](./erd/erd-core-v2.svg)

The original [erd-core-v1.mmd](./erd/erd-core-v1.mmd) is preserved as the earlier five-entity design. Version 2 expands the ERD to cover all models and relations in the current Prisma schema.

```mermaid
erDiagram
    USER ||--o{ ORDER : "places"
    USER ||--o{ PAYMENT : "makes"
    USER ||--o| CART : "has"
    CART ||--o{ CART_ITEM : "contains"
    PRODUCT ||--o{ CART_ITEM : "selected for"
    PROMOTION o|--o{ ORDER : "applied to"
    ORDER ||--o{ ORDER_ITEM : "contains"
    PRODUCT ||--o{ ORDER_ITEM : "ordered as"
    ORDER_ITEM ||--o{ ORDER_ITEM_TOPPING : "has"
    TOPPING ||--o{ ORDER_ITEM_TOPPING : "selected as"
    ORDER ||--o{ PAYMENT : "attempts"

    USER {
        uuid id PK
        string name
        string email UK "unique, lowercase"
        string passwordHash
        string role "default CUSTOMER"
        boolean blocked "default false"
        int loyaltyPoints "default 0"
        datetime createdAt
    }

    PRODUCT {
        uuid id PK
        string name
        int price "whole VND; size S base price"
        string imageUrl
        int stock "default 0"
        int version "default 0; optimistic lock"
    }

    TOPPING {
        uuid id PK
        string name UK
        int price "whole VND"
        int stock "default 50"
        boolean active "default true"
    }

    CART {
        uuid id PK
        uuid userId FK "unique"
        string promoCode "optional"
        datetime updatedAt
    }

    CART_ITEM {
        uuid id PK
        uuid cartId FK
        uuid productId FK
        Size size
        int qty
        string[] toppingIds "default empty; IDs only, no FK"
    }

    ORDER {
        uuid id PK
        string code UK "BL-YYYY-NNNN"
        uuid userId FK
        OrderStatus status "default PENDING"
        int subtotal
        int discountAmount "default 0"
        int total
        uuid promotionId FK "optional"
        string promoCode "optional"
        datetime createdAt
        datetime updatedAt
    }

    ORDER_ITEM {
        uuid id PK
        uuid orderId FK
        uuid productId FK
        Size size
        int qty
        int unitPrice "snapshot at order time"
        int lineTotal
    }

    ORDER_ITEM_TOPPING {
        uuid orderItemId FK "part of composite PK"
        uuid toppingId FK "part of composite PK"
        int unitPrice "snapshot at order time"
    }

    PAYMENT {
        uuid id PK
        uuid orderId FK
        uuid userId FK
        string idempotencyKey "unique with userId"
        string requestHash
        int amount "whole VND"
        PaymentMethod method
        PaymentStatus status
        datetime createdAt
        datetime refundedAt "optional"
    }

    PROMOTION {
        uuid id PK
        string code UK
        PromotionType type
        int value
        int minOrderTotal "default 0"
        datetime validFrom
        datetime validTo
        boolean active "default true"
        int usageLimit "optional"
        int usedCount "default 0"
    }

    note for ORDER "OrderStatus: PENDING | PAID | PAYMENT_FAILED | PREPARING | READY | COMPLETED | CANCELLED"
    note for CART_ITEM "Size: S | M | L. toppingIds is an array without a topping foreign key."
    note for ORDER_ITEM_TOPPING "Composite primary key: orderItemId + toppingId."
    note for PAYMENT "PaymentMethod: WALLET | CARD. PaymentStatus: SUCCESS | FAILED | REFUNDED. Unique key: userId + idempotencyKey."
    note for PROMOTION "PromotionType: PERCENT | FIXED."
```

The ERD maps all ten Prisma models in [`apps/api/prisma/schema.prisma`](../../apps/api/prisma/schema.prisma) to the code that reads or updates them.

| ERD entity | Schema model | Related code path |
| --- | --- | --- |
| `USER` | `User` | [`apps/api/src/modules/auth/auth.service.ts`](../../apps/api/src/modules/auth/auth.service.ts) — `AuthService.login`; orders/payments use the user's ID. |
| `PRODUCT` | `Product` | [`apps/api/src/modules/products/products.service.ts`](../../apps/api/src/modules/products/products.service.ts) — `list`, `findOne`; [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — stock updates. |
| `TOPPING` | `Topping` | [`apps/api/src/modules/products/products.service.ts`](../../apps/api/src/modules/products/products.service.ts) — `findOne`; [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — stock checks and updates. |
| `CART` | `Cart` | [`apps/api/src/modules/cart/cart.service.ts`](../../apps/api/src/modules/cart/cart.service.ts) — `get`, `replace`. |
| `CART_ITEM` | `CartItem` | [`apps/api/src/modules/cart/cart.service.ts`](../../apps/api/src/modules/cart/cart.service.ts) — `replace`, `toResponse`; topping IDs are stored as an array, not foreign keys. |
| `ORDER` | `Order` | [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `create`, `listMine`, `findByCode`, `transition`. |
| `ORDER_ITEM` | `OrderItem` | [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — `create`; stores order-time size, quantity, and price snapshots. |
| `ORDER_ITEM_TOPPING` | `OrderItemTopping` | [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — created with each order item; [`apps/api/src/modules/orders/topping-usage.ts`](../../apps/api/src/modules/orders/topping-usage.ts) — counts topping stock usage. |
| `PAYMENT` | `Payment` | [`apps/api/src/modules/payments/payments.service.ts`](../../apps/api/src/modules/payments/payments.service.ts) — `processPayment`. |
| `PROMOTION` | `Promotion` | [`apps/api/src/modules/promotions/promotions.service.ts`](../../apps/api/src/modules/promotions/promotions.service.ts) — `validate`, `applyToOrder`; [`apps/api/src/modules/orders/orders.service.ts`](../../apps/api/src/modules/orders/orders.service.ts) — applies a promotion when creating an order. |

This ERD includes all ten Prisma models. `CartItem.toppingIds` is intentionally shown as an ID array without a foreign-key relationship; order-item toppings use the `OrderItemTopping` join model. Optional fields, enum values, and the composite keys are called out in the diagram notes. The Prisma schema remains the source of truth.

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
