# Payment workflows
## Payment methods
Stripe Checkout for card/online payment, plus direct bank transfer claims, cash/manual receipts if authorised. Membership fees, match fees and other club charges. Fee schedules configurable per club/season/team; optional concessions, partial payments, refunds and waivers.

## Core entities
fee_definition, fee_obligation, payment_attempt, payment_claim, payment_receipt, allocation, refund, waiver, audit_event. All club-owned records tenant scoped. Do not equate a claim with a receipt.

## Bank transfer lifecycle
1. Member views an outstanding obligation and selects 'Paid by Direct Bank Transfer'.
2. Member submits amount, date, reference, optional note. Status = pending verification; balance remains unverified.
3. Treasurer checks actual club bank transactions outside the app.
4. Treasurer approves, rejects with reason, or requests clarification.
5. On approval, create verified receipt/allocation, update balance and record actor/time/audit event.
6. Prevent self-approval, duplicate allocation and overpayment; support partial payment and corrections through audit events.

## Stripe lifecycle
Server creates hosted Checkout session with immutable obligation reference; webhook verifies signature, idempotency and amount/currency/club mapping; only confirmed provider event creates receipt. Handle expired sessions, retries, disputes and refunds.

## Controls
Separate member/captain/treasurer permissions, reconcile to bank/provider statements, no card data stored in app, receipts immutable or corrected via reversing entries, club-specific payout accounts for future tenants.
