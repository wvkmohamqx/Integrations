# Ada CX + NICE CXone — Green / Yellow / Red spec

Reconstructed 2026-12-11 from saved notes after the original chat was deleted. Not verbatim; no build/adoption decision recorded.

## Lanes
- **Green** — stays in Ada. Authenticated, low-risk, reversible, API action available. Ada executes; no CXone contact.
- **Yellow** — Ada prepares the action; a human in CXone approves / edits / rejects / takes over. Only the approval service executes, with audit logging. Voice: collect + authenticate, then callback or async confirmation instead of holding the caller.
- **Red** — straight to a human in a separate high-priority CXone chat/voice skill. Fraud/security, irreversible, complaint/regulatory, or sensitive unauthenticated cases.

## Fields that decide the lane
`intent` · `authenticated` / auth level · `risk_level` · `confidence_score` · `amount` (money involved, if any) · `reversible` · `sentiment` / urgency · `fraud_flag`, `complaint_flag`, `vulnerability_flag`

## Fields that route it in CXone
`lane` (green/yellow/red) · `channel` (chat/voice) · `priority` / SLA · `customer_id` / `account_id` · `callback_number` (voice yellow) · `language`

## Fields for the agent / approval screen pop
`summary` + `conversation_id` / transcript · `proposed_action` · `action_parameters` (amount, account, reason, etc.) · `reason_code` (policy rule that triggered yellow/red) · `reference_id` (audit)

## One line
Intent + auth + risk + confidence + amount + reversible decides the lane; lane + priority + proposed_action is what CXone and the human work from.

## Worked examples — same fields, three lanes

### Green example: "What's my balance?"
Customer asks for a balance in chat. Read-only, authenticated, no money moves.

| Field | Example value |
|---|---|
| `intent` | `check_balance` |
| `auth_level` | `member_authenticated` |
| `risk_level` | `low` |
| `confidence_score` | `0.94` |
| `amount` | `0` (no money moved) |
| `reversible` | `yes` |
| `sentiment` | `neutral` |
| `urgency` | `low` |
| `fraud_flag` | `false` |
| `complaint_flag` | `false` |
| `vulnerability_flag` | `false` |
| `channel` | `chat` |
| `lane` | `green` |
| `priority` | `P3` |
| `proposed_action` | `read_only_lookup` |
| `action_parameters` | account ending 4821 |
| `reason_code` | `LOW_RISK_READ_ONLY` |

**Outcome:** Ada calls the balance API and answers. No CXone contact.

### Yellow example: "Dispute this $85 charge"
Customer disputes a charge. Money is involved and the action needs a human check, but it is reversible.

| Field | Example value |
|---|---|
| `intent` | `dispute_transaction` |
| `auth_level` | `member_authenticated` |
| `risk_level` | `medium` |
| `confidence_score` | `0.82` |
| `amount` | `85.00` USD |
| `reversible` | `yes` |
| `sentiment` | `frustrated` |
| `urgency` | `normal` |
| `fraud_flag` | `false` |
| `complaint_flag` | `false` |
| `vulnerability_flag` | `false` |
| `channel` | `chat` |
| `lane` | `yellow` |
| `priority` | `P2` |
| `proposed_action` | `initiate_dispute` |
| `action_parameters` | $85.00, transaction 9F42, reason: "did not recognise charge" |
| `reason_code` | `MONEY_MOVEMENT_NEEDS_APPROVAL` |

**Outcome:** Ada prepares the dispute and creates a CXone Work Item. A human clicks Approve / Edit / Reject / Take over. Only the approval service executes it, with audit logging. On voice, Ada collects and authenticates, then offers a callback or async confirmation instead of holding the caller.

### Red example: "Someone used my card — I think it's fraud"
Customer reports suspected fraud. High risk, possibly irreversible, goes straight to a human.

| Field | Example value |
|---|---|
| `intent` | `report_fraud` |
| `auth_level` | `guest` (not authenticated) |
| `risk_level` | `high` |
| `confidence_score` | `0.91` |
| `amount` | `1200.00` USD attempted (or `unknown`) |
| `reversible` | `no` |
| `sentiment` | `distressed` |
| `urgency` | `urgent` |
| `fraud_flag` | `true` |
| `complaint_flag` | `false` |
| `vulnerability_flag` | `false` |
| `channel` | `voice` |
| `lane` | `red` |
| `priority` | `P1` |
| `proposed_action` | `none` — Ada does not act |
| `action_parameters` | card ending 7710, last transaction flagged |
| `reason_code` | `FRAUD_SUSPECTED` |

**Outcome:** Normal Ada-to-CXone handoff into a separate high-priority chat/voice skill. A human takes over immediately; Ada does not execute any money or account action.

## Allowed values for each field

| Field | Allowed values |
|---|---|
| `intent` | `check_balance`, `view_transactions`, `update_contact_details`, `reset_password`, `dispute_transaction`, `request_fee_refund`, `increase_limit`, `change_address`, `report_fraud`, `report_card_lost_stolen`, `account_takeover_suspected`, `complaint`, `close_account` |
| `auth_level` | `guest` (not authenticated), `member_basic` (logged in, no MFA), `member_authenticated` (MFA / verified), `step_up_failed` |
| `risk_level` | `low`, `medium`, `high` |
| `confidence_score` | `0.00–1.00`; `≥0.85` high, `0.65–0.84` medium, `<0.65` low |
| `amount` | `0` / `null` (no money), or a USD number; bands: `0`, `1–99`, `100–999`, `1000+` |
| `reversible` | `yes`, `no` |
| `sentiment` | `neutral`, `frustrated`, `distressed`, `angry` |
| `urgency` | `low`, `normal`, `high`, `urgent` |
| `fraud_flag` / `complaint_flag` / `vulnerability_flag` | `true`, `false` |
| `channel` | `chat`, `voice` |
| `lane` | `green`, `yellow`, `red` |
| `priority` | `P3` (normal), `P2` (high), `P1` (urgent) |
| `language` | `en`, `es`, and other supported language codes |
| `proposed_action` | `read_only_lookup`, `initiate_dispute`, `refund_fee`, `update_details`, `none` (red — Ada does not act) |
| `reason_code` | `LOW_RISK_READ_ONLY`, `MONEY_MOVEMENT_NEEDS_APPROVAL`, `FRAUD_SUSPECTED`, `COMPLAINT_OR_REGULATORY`, `UNAUTHENTICATED_SENSITIVE`, `LOW_CONFIDENCE` |
| `customer_id` / `account_id` | customer / account identifier, or `null` for a guest |
| `callback_number` | phone number for voice yellow callback, or `null` |
| `summary` / `conversation_id` / transcript | free text / conversation reference passed to the agent screen pop |
| `reference_id` | audit / case reference, e.g. `REF-2026-…` |
