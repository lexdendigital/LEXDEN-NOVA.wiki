# Orders

Orders represent customer purchases made through LEXDEN NOVA.

## Order Lifecycle

```text
Customer
   |
   v
Checkout
   |
   v
Payment
   |
   v
Payment Verification
   |
   v
Order Creation
   |
   v
Order Processing
   |
   v
Fulfillment
   |
   v
Delivery / Completion
Important
An order should only be treated as paid after trusted payment verification.
Order Data
The exact order structure must match the current application database.