# System Architecture

## High-Level Flow

```text
Customer
   |
   v
LEXDEN NOVA Website
   |
   +---- Product System
   |
   +---- Customer Account
   |
   +---- Nova AI
   |
   +---- Checkout
   |
   +---- Admin Portal
   |
   v
Backend / APIs
   |
   +---- Payment Services
   |
   +---- Database Services
   |
   +---- AI Services
   |
   +---- Supplier Services
   |
   +---- Email Services
   |
   +---- Media Services
Architecture Principles
Keep sensitive operations on trusted backend services.
Never trust client-side payment status alone.
Protect API credentials.
Validate user input.
Keep external integrations isolated.
Document major architecture changes.
Important
The exact architecture must always be verified against the current source code and deployment configuration.