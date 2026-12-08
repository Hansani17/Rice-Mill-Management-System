# Database schema (from the EER diagram)

Source of truth for code: `apps/api/prisma/schema.prisma`. This file explains it. Update both together.
Colour groups in the ER diagram: red = auth/finance-people, orange = sales, blue = partners/purchases,
green = inventory/production, yellow = delivery, purple = AI/alerts, white = misc.

## Naming
- ER `xxx_id` primary keys became `id` in Prisma. Prisma fields are camelCase, tables snake_case (`@@map`).
- Typos in the diagram were corrected: `basic_salaty`->`basicSalary`, `salary_adjestment`->`salary_adjustment`,
  `theshold_value`->`thresholdValue`, `severaty`->`severity`, `forcast`->`forecast`, `horizen_date`->`horizonDate`,
  `payment_satatus`->`paymentStatus`, `yeild_pct`->`yieldPct`, `expence`->`expense`.

## Entities by module
| Module | Tables |
|---|---|
| Auth/audit | `user_account`, `audit_log` |
| Partners | `business_partner` (is_supplier, is_customer flags) |
| M1 Procurement | `paddy_type`, `paddy_purchase`, `paddy_stock_adjustment` |
| M2 Production | `product`, `production_batch`, `rice_stock_adjustment`, `selling_price` |
| M3 Sales | `sales_order`, `order_line`, `rice_sale`, `sale_line`, `by_product`, `by_product_sale` |
| M3 Delivery | `delivery_run`, `delivery_stop`, `stop_line` |
| M4 Finance | `payment`, `expense`, `cash_book_day`, `employee`, `salary_adjustment`, `salary_payment`, `leave_record` |
| M5 AI | `alert`, `alert_setting`, `ai_summary`, `notification`, `ai_chat_log`, `price_news_item`, `price_forecast` |

## Key relationships
- `business_partner` 1—N `paddy_purchase`, `sales_order`, `rice_sale`, `by_product_sale`
- `paddy_type` 1—N `paddy_purchase`, `production_batch`, `paddy_stock_adjustment`, `price_news_item`, `price_forecast`
- `product` 1—N `production_batch`, `selling_price`, `order_line`, `sale_line`, `rice_stock_adjustment`
- `sales_order` 1—N `order_line`; `sales_order` 1—0..N `rice_sale`; `sales_order` 1—N `delivery_stop`
- `delivery_run` 1—N `delivery_stop` 1—N `stop_line` (N—1 `order_line`)
- `rice_sale` 1—N `sale_line`; `rice_sale` may link to `delivery_stop` (sale created at delivery)
- `payment` N—1 one of `paddy_purchase` / `rice_sale` / `by_product_sale` (see rule below)
- `expense` optionally N—1 `delivery_run` (transport cost per kg delivered)
- `employee` 1—N `salary_adjustment`, `salary_payment`, `leave_record`
- `alert` optionally references partner / batch / product; `notification` references an alert OR an AI summary
- `user_account` 1—N `audit_log`, `ai_chat_log`
- `ai_chat_log` reads all tables through read-only functions only (dotted line in the diagram)

## Rules the DB/app must enforce
1. `payment`: exactly one of the three FKs is non-null. Prisma cannot express this, so add a raw SQL migration:
   ```sql
   ALTER TABLE payment ADD CONSTRAINT payment_one_target CHECK (
     (paddy_purchase_id IS NOT NULL)::int + (rice_sale_id IS NOT NULL)::int + (by_product_sale_id IS NOT NULL)::int = 1);
   ```
2. `balance`, `paymentStatus` on purchases/sales are derived from payments; recompute in a service, inside a transaction.
3. Voided rows keep `isVoid=true` + `voidReason`; every void/change writes `audit_log`.
4. `delivery_stop (runId, stopNo)` unique. `salary_payment (employeeId, salaryMonth)` unique.
5. Derived-not-stored ideally: stock, yield (stored on batch for fast analytics), balances (stored for reports, recomputed on change).

## Assumptions made while converting (please confirm)
- Enum values for `PaymentStatus`, `ProcessType`, `OrderStatus`, `DeliveryStatus` come from the overview doc;
  `method`, `category`, `channel`, `alertType`, `severity`, `status` on alerts are plain strings for now.
- `production_batch` has `productId` (the diagram shows Product—Production_batch) and `yieldPct` stored.
- By-product quantities per batch (husk, polisher, broken rice) are optional in the overview doc but have no
  table in the diagram. Decide: add `batch_by_product(batchId, byProductId, quantityKg)`.
- `rice_sale.orderId`/`stopId` are optional (walk-in sales with no order).
- Weighted-average paddy cost and the reorder interval are computed, not stored.

## Open questions for the next meeting
- Where is `leave_record` used vs `salary_payment.leaveDays` (duplicate)?
- Does `paddy_type` also cover "Red"? (overview lists Samba, Nadu, Red)
- Should `selling_price` also exist for by-products, or is `by_product.pricePerKg` enough?
