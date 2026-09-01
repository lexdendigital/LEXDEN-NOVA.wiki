# Payments

Payments allow customers to pay for supported products or services.

## Payment Principles

- Use the configured payment provider.
- Never trust browser-only payment confirmation.
- Verify transactions through trusted backend logic.
- Record payment results safely.
- Handle failed and cancelled payments correctly.

## Payment States

Typical states may include:

- Pending
- Successful
- Failed
- Cancelled
- Reversed

The actual states must match the current implementation.

## Security

Never publish secret payment credentials in the Wiki.