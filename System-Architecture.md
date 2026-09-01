# System Architecture

## High-Level Architecture

```text
                    ┌──────────────────────┐
                    │      CUSTOMER        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │    LEXDEN NOVA       │
                    │      WEBSITE         │
                    └──────────┬───────────┘
                               │
             ┌─────────────────┼─────────────────┐
             │                 │                 │
             ▼                 ▼                 ▼
        Product System     Nova AI          Account System
             │                 │                 │
             └─────────────────┼─────────────────┘
                               │
                               ▼
                         Backend / APIs
                               │
             ┌─────────────────┼──────────────────┐
             │                 │                  │
             ▼                 ▼                  ▼
         Paystack          Database          External APIs
             │                 │                  │
             └─────────────────┼──────────────────┘
                               │
                               ▼
                       Order Processing
                               │
                               ▼
                     Supplier / Fulfillment