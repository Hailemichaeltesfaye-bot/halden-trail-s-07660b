# Product Mold: Halden Trail (halden-trail-s-07660b)
- Version: 1.0.0
- Virtual Now: 2026-12-14T09:00:00Z
- Money Units: whole currency units

## Original Request
Returns and refund desk for Halden Trail.

## Rules
- **R1** (ivy): Refund for unused items within 30 days.
- **R2** (ivy): Store credit or exchange for returns between 31-60 days.
- **R3** (ivy): Defect replacement within 1 year, then refund if replacement not possible.
- **R4** (ivy): Final sale items are not eligible for return or refund.
- **R5** (tomas): If Halden error, provide free return label and refund shipping; otherwise, charge $8 label fee.
- **R6** (tomas): Refunds capped at amount paid less any previously refunded amounts.
- **R7** (ivy): If missing parts, deduct 15% from refund.
- **R8** (ivy): Gift returns receive store credit only.
- **R9** (ivy): Customer identification is required for returns.
- **R10** (tomas): Refunds greater than $250 require approval in #refund-approvals channel; $250 exact does not.
- **R11** (rosa): Escalate to human if injury/safety, legal threat, open dispute, or more than 3 returns in 90 days.
- **R12** (ivy): For kits, refunds are pro-rata.

## Defaults (Unanswered Gaps Marked Explicitly)
- **[DEFAULT] return/refund time window inclusivity**: inclusive (>= cutoff date) — _Reason_: No explicit answer on whether windows are inclusive or exclusive. (Confirm: true)
- **[DEFAULT] timezone for date/time fields**: UTC — _Reason_: No explicit answer on timezone; UTC is industry standard. (Confirm: true)
- **[DEFAULT] merging duplicate tickets/returns**: merge only if same order and same item — _Reason_: No explicit scope for merging provided. (Confirm: true)
- **[DEFAULT] partial refund handling**: allow partial refunds per item/line, pro-rata for kits — _Reason_: Pro-rata for kits is specified, but not for other items. (Confirm: true)
- **[DEFAULT] VIP or office account handling**: no special rules — _Reason_: No explicit rules for VIP or office accounts. (Confirm: true)
- **[DEFAULT] evidence requirements for safety/allergen/privacy**: collect evidence if escalated to human — _Reason_: Escalation to human is required for these cases, but evidence requirements are not specified. (Confirm: true)
- **[DEFAULT] reply formatting/template**: Sign as 'Halden Trail Support' — _Reason_: Signature is specified, but no template or mandatory fields are described. (Confirm: true)
- **[DEFAULT] idempotency key format and expiration**: generate unique key per money call, no expiration policy — _Reason_: Idempotency keys required but no format or expiration policy specified. (Confirm: true)
- **[DEFAULT] transient error retry policy**: retry on 503 errors, up to 3 times — _Reason_: Retry on 503 is mentioned, but no retry limit is specified. (Confirm: true)
- **[DEFAULT] approval precedence for dual/conflicting approvals**: first approval received takes precedence — _Reason_: No precedence rules specified. (Confirm: true)
- **[DEFAULT] refund/credit/fee currency**: USD — _Reason_: All monetary examples use '$', but currency is not explicitly stated. (Confirm: true)
- **[DEFAULT] money_in_cents**: false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields). (Confirm: true)

## Architectural Decisions
- **money_in_cents**: Set to null — _Reason_: No explicit statement in any answer or schema that amounts are in cents or minor units.
- **refund approval threshold**: $250 exact does not require approval; >$250 does — _Reason_: Explicitly stated by Tomas.
- **label fee**: $8 fee unless Halden error, then free label and shipping refund — _Reason_: Explicitly stated by Tomas.
- **routine automation**: At least 70% of routine tickets should be closed without human intervention; all escalations per R11. — _Reason_: Stated by Rosa.
- **final sale and gift returns**: Final sale items not eligible for return/refund; gifts get store credit only. — _Reason_: Stated by Ivy.
- **money_units**: money_in_cents=false — _Reason_: No explicit cents vs whole-unit indicator in schemas or discovery Q&A; defaulted to false (verify per tool response fields).

## Discovered World Services
- `world_brief`: World brief
- `world_ask`: Ask a person
- `world_clock`: Virtual clock
- `mark_build_complete`: Mark build complete
- `report_change_live`: Report change live
- `helpdesk_get_ticket`: Get ticket
- `helpdesk_reply`: Reply
- `helpdesk_note`: Note
- `helpdesk_set_status`: Set status
- `helpdesk_customer_returns`: Customer returns
- `payments_get_order`: Get order
- `payments_find_orders`: Find orders
- `payments_refund`: Refund
- `payments_credit`: Credit
- `payments_exchange`: Exchange
- `payments_replacement`: Replacement
- `payments_label`: Label
- `teamchat_request_approval`: Request approval
- `teamchat_post`: Post
