# System Testing Report — Admin Module (Wallet-Lite API)

## 1. Test Plan

**Scope:** `POST /admin/agents/:id/float`, `POST /admin/users/:id/status`, `GET /admin/kyc`, `POST /admin/kyc/:userId/approve`, `POST /admin/kyc/:userId/reject`, `POST /admin/transactions/:id/reverse`, `POST /admin/disputes/:id/review`, `POST /admin/disputes/:id/resolve` (with setup fixtures via `/_internal/*`, `/auth/*`, `/me`, `/transactions/*`, `/kyc`, and `/disputes`).

- **Base URL:** `https://stqa.mobaswir.live/api/stqa-test-wallet`
- **Access Header:** `X-STQA-Key: stqa-test-wallet`
- **Seeded Admin:** `admin@wallet.lab` / `admin123`

| Role | Name | Email | Phone | PIN | Notes |
|---|---|---|---|---|---|
| Admin | Admin (seeded) | `admin@wallet.lab` | — | — | No wallet or PIN |
| Customer | Customer Forkan Ahmed | `forkan.ahmed@wallet.test` | `01744323596` | `12345` | Starts at `BASIC` |
| Customer | Customer Rashed Karim | `rashed.karim@wallet.test` | `01876543218` | `12345` | Starts at `BASIC` |
| Agent | Agent Mizanur Rahman | `mizanur.rahman@wallet.test` | `01923456784` | `99999` | Loaded with 5,000,000 poisha float |
| Merchant | Merchant Sultan Traders | `sultan.traders@wallet.test` | `01634567892` | `55555` | 1% merchant fee (cap 10,000) |

| Endpoint | Input Choice | Preconditions | Expected Response | Expected Status |
|---|---|---|---|---|
| `POST /admin/agents/:id/float` | Admin token, agent ID, `{"amount": 5000000}` | Agent exists; `FLOAT_POOL` >= 5,000,000 | `float_load` transaction; agent credited 5,000,000 | 201 |
| `POST /admin/agents/:id/float` | Admin token, customer ID, `{"amount": 100000}` | Customer exists | `{"error": "Float can only be loaded to agent accounts"}` | 400 |
| `POST /admin/agents/:id/float` | No `Authorization` header | Agent exists | `{"error": "Missing token"}` | 401 |
| `POST /admin/agents/:id/float` | Customer token, agent ID, `{"amount": 100000}` | Customer and agent exist | `{"error": "Only admin accounts can perform this action"}` | 403 |
| `POST /admin/users/:id/status` | Admin token, customer ID, `{"status": "suspended"}` | User is `active` | User object with `status: "suspended"` | 200 |
| `POST /admin/users/:id/status` | Admin token, customer ID, `{"status": "suspended"}` | User is already `suspended` | `{"error": "User is already suspended"}` | 409 |
| `POST /admin/users/:id/status` | Admin token, customer ID, `{"status": "active"}` | User is `suspended` | User object with `status: "active"` | 200 |
| `POST /admin/users/:id/status` | Admin token, admin ID, `{"status": "suspended"}` | Admin account exists | `{"error": "Admin accounts cannot be suspended"}` | 400 |
| `POST /admin/users/:id/status` | Admin token, customer ID, `{"status": "banned"}` | User exists | `{"error": "status must be one of active, suspended"}` | 400 |
| `GET /admin/kyc` | Admin token, `filter_field=status&filter_value=submitted` | Submitted KYC records exist | Array of `submitted` KYC records | 200 |
| `POST /admin/kyc/:userId/approve` | Admin token, customer ID | KYC is `submitted` | `status: "verified"`, customer tier becomes `FULL` | 200 |
| `POST /admin/kyc/:userId/approve` | Admin token, customer ID | KYC is already `verified` | `{"error": "KYC is not awaiting review"}` | 409 |
| `POST /admin/kyc/:userId/reject` | Admin token, customer ID, `{}` | KYC is `submitted` | `{"error": "reason is required"}` | 400 |
| `POST /admin/kyc/:userId/reject` | Admin token, customer ID, `{"reason": "NID unreadable"}` | KYC is `submitted` | `status: "rejected"`, `rejectionReason` set | 200 |
| `POST /admin/transactions/:id/reverse` | Admin token, `cash_in` transaction ID | Within 24h; no refunds; recipient covers debit | `reversal` transaction; original `status: "reversed"` | 201 |
| `POST /admin/transactions/:id/reverse` | Admin token, already-reversed transaction ID | Transaction is `reversed` | `{"error": "Transaction has already been reversed"}` | 409 |
| `POST /admin/transactions/:id/reverse` | Admin token, `refund` transaction ID | Refund transaction exists | `{"error": "Only send, cash_in, cash_out and merchant_payment transactions can be reversed"}` | 400 |
| `POST /admin/transactions/:id/reverse` | Admin token, `00000000-0000-0000-0000-000000000000` | None | `{"error": "Transaction not found"}` | 404 |
| `POST /admin/disputes/:id/review` | Admin token, dispute ID | Dispute is `opened` | Dispute `status: "under_review"` | 200 |
| `POST /admin/disputes/:id/review` | Admin token, dispute ID | Dispute is `under_review` | `{"error": "Dispute is not in opened state"}` | 409 |
| `POST /admin/disputes/:id/resolve` | Admin token, `{"decision": "nonsense", "amount": 100}` | Dispute is `under_review` | `{"error": "decision must be refund or reject"}` | 400 |
| `POST /admin/disputes/:id/resolve` | Admin token, `{"decision": "refund"}` | Dispute is `under_review` | `{"error": "amount must be a positive integer (poisha)"}` | 400 |
| `POST /admin/disputes/:id/resolve` | Admin token, `{"decision": "reject"}` | Dispute is `under_review` | `{"error": "note is required when rejecting"}` | 400 |
| `POST /admin/disputes/:id/resolve` | Admin token, `{"decision": "refund", "amount": 3000, "note": "partial agreed"}` | Dispute `under_review`; merchant balance sufficient | `status: "refunded"`, `refundedAmount: 3000`, `refundTransactionId` | 200 |

---

## 2. Test Cases

| ID | Lab ID | Short Title | Endpoint | Pre-conditions | Steps | Expected Status Code + Result | Actual Status Code + Result | Verdict |
|---|---|---|---|---|---|---|---|---|
| S01 | `d33f33` | Reset database | `POST /_internal/reset-database` | API reachable | Send POST with `X-STQA-Key` | `200` — `{"status": "reset"}` | `200 OK` | Pass |
| S02 | `bdc36c` | Clear fake clock | `POST /_internal/clock` | API reachable | Send `{"now": null}` | `200` — `{"status": "clock cleared"}` | `200 OK` | Pass |
| S03 | `5c7b3b` | Admin login | `POST /auth/login` | Seeded admin exists | Login with `admin@wallet.lab` / `admin123` | `200` — Admin JWT returned | `200 OK` | Pass |
| S04 | `5b19b3` | Get admin profile | `GET /me` | Admin logged in | Send GET with admin token | `200` — Admin user profile returned | `200 OK` | Pass |
| S05 | `2c9e6b` | Register Customer Forkan | `POST /auth/register` | Clean DB | Register `forkan.ahmed@wallet.test` (`customer`, PIN `12345`) | `201` — Customer created (`BASIC`) | `201 Created` | Pass |
| S06 | `9be6b0` | Register Customer Rashed | `POST /auth/register` | Clean DB | Register `rashed.karim@wallet.test` (`customer`, PIN `12345`) | `201` — Customer created (`BASIC`) | `201 Created` | Pass |
| S07 | `279753` | Register Agent Mizan | `POST /auth/register` | Clean DB | Register `mizanur.rahman@wallet.test` (`agent`, PIN `99999`) | `201` — Agent created | `201 Created` | Pass |
| S08 | `2e9ff8` | Register Merchant Sultan | `POST /auth/register` | Clean DB | Register `sultan.traders@wallet.test` (`merchant`, PIN `55555`) | `201` — Merchant created | `201 Created` | Pass |
| S09 | `b9a1d2` | Login Customer Forkan | `POST /auth/login` | Forkan registered | Login as `forkan.ahmed@wallet.test` | `200` — Forkan JWT returned | `200 OK` | Pass |
| S10 | `88d07c` | Login Customer Rashed | `POST /auth/login` | Rashed registered | Login as `rashed.karim@wallet.test` | `200` — Rashed JWT returned | `200 OK` | Pass |
| S11 | `a229bd` | Login Agent Mizan | `POST /auth/login` | Mizan registered | Login as `mizanur.rahman@wallet.test` | `200` — Mizan JWT returned | `200 OK` | Pass |
| S12 | `ef4300` | Login Merchant Sultan | `POST /auth/login` | Sultan registered | Login as `sultan.traders@wallet.test` | `200` — Sultan JWT returned | `200 OK` | Pass |
| S13 | `bad870` | Load 5M float to Agent | `POST /admin/agents/:id/float` | Admin logged in, Agent Mizan exists | Send `{"amount": 5000000}` for Mizan (`78edf6c3-...`) | `201` — `float_load` tx; Mizan float = 5,000,000 | `201 Created` | Pass |
| S14 | `55a965` | Cash-in 300,000 to Forkan | `POST /transactions/cash-in` | Mizan float >= 300,000 | Send `customerPhone: "01744323596"`, `amount: 300000`, `pin: "99999"` | `201` — `cash_in` tx (`agentCommission: 1500`) | `201 Created` | Pass |
| S15 | `8eab1a` | Cash-in 50,000 to Rashed | `POST /transactions/cash-in` | Mizan float >= 50,000 | Send `customerPhone: "01876543218"`, `amount: 50000`, `pin: "99999"` | `201` — `cash_in` tx (`agentCommission: 250`) | `201 Created` | Pass |
| S16 | `b6140f` | Forkan pays Merchant 10,050 | `POST /transactions/merchant-payment` | Forkan balance >= 10,050 | Send `merchantPhone: "01634567892"`, `amount: 10050`, `pin: "12345"` | `201` — `merchant_payment` (`merchantFee: 101`, merchant net `+9949`) | `201 Created` | Pass |
| S17 | `285664` | Merchant refunds 100 | `POST /transactions/:id/refund` | Payment `0813dd23-...` completed | Send `{"amount": 100, "pin": "55555"}` as Sultan | `201` — `refund` tx (`feeReturned: 1`) | `201 Created` | Pass |
| S18 | `1d556f` | Forkan submits KYC | `POST /kyc` | Forkan `unverified` | Submit `nidNumber: "2210567890"`, `dateOfBirth: "1999-05-20"` | `201` — KYC `status: "submitted"` | `201 Created` | Pass |
| S19 | `7083a1` | Rashed submits KYC | `POST /kyc` | Rashed `unverified` | Submit `nidNumber: "9876543210"`, `dateOfBirth: "1998-03-10"` | `201` — KYC `status: "submitted"` | `201 Created` | Pass |
| A02 | `7156d9` | Admin loads float to Agent | `POST /admin/agents/:id/float` | Admin token, Mizan exists | Send `{"amount": 5000000}` for Mizan (`78edf6c3-...`) | `201` — `float_load` tx created | `201 Created` | Pass |
| A03 | `2a0210` | Float load to non-Agent | `POST /admin/agents/:id/float` | Admin token, Forkan is customer | Send `{"amount": 100000}` for Forkan (`8abaca14-...`) | `400` — `"Float can only be loaded to agent accounts"` | `400 Bad Request` | Pass |
| A04 | `1db190` | Float load without token | `POST /admin/agents/:id/float` | No `Authorization` header | Send `{"amount": 100000}` for Mizan | `401` — `"Missing token"` | `401 Unauthorized` | Pass |
| A05 | `dcc843` | Customer loads float | `POST /admin/agents/:id/float` | Forkan customer token | Send `{"amount": 100000}` for Mizan using Forkan's token | `403` — `"Only admin accounts can perform this action"` | `201 Created` (float loaded by customer) | **Fail (D-1)** |
| A06 | `b165a6` | Admin suspends Customer Rashed | `POST /admin/users/:id/status` | Admin token, Rashed `active` | Send `{"status": "suspended"}` for Rashed (`3ef6ae8e-...`) | `200` — User `status: "suspended"` | `200 OK` | Pass |
| A07 | `262cd7` | Suspend already-suspended user | `POST /admin/users/:id/status` | Rashed `suspended` | Repeat `{"status": "suspended"}` for Rashed | `409` — `"User is already suspended"` | `409 Conflict` | Pass |
| A08 | `53ba7c` | Admin reactivates Rashed | `POST /admin/users/:id/status` | Rashed `suspended` | Send `{"status": "active"}` for Rashed | `200` — User `status: "active"` | `200 OK` | Pass |
| A09 | `94ed9f` | Suspend admin account | `POST /admin/users/:id/status` | Admin token | Send `{"status": "suspended"}` for Admin (`cc80dc34-...`) | `400` — `"Admin accounts cannot be suspended"` | `400 Bad Request` | Pass |
| A10 | `d041d6` | Invalid status value | `POST /admin/users/:id/status` | Admin token, Rashed exists | Send `{"status": "banned"}` for Rashed | `400` — `"status must be one of active, suspended"` | `400 Bad Request` | Pass |
| A11 | `no-id` | List submitted KYC | `GET /admin/kyc` | Admin token, S18 & S19 submitted | Query `?filter_field=status&filter_value=submitted` | `200` — Array of `submitted` KYC records | `200 OK` (array response has no `_lab.requestId`) | Pass |
| A12 | `eb13b3` | Approve Forkan KYC | `POST /admin/kyc/:userId/approve` | Forkan KYC `submitted` | Send POST for Forkan (`8abaca14-...`) as Admin | `200` — `status: "verified"`, tier upgraded to `FULL` | `200 OK` | Pass |
| A13 | `f3ad03` | Approve verified KYC again | `POST /admin/kyc/:userId/approve` | Forkan KYC `verified` | Repeat POST for Forkan as Admin | `409` — `"KYC is not awaiting review"` | `409 Conflict` | Pass |
| A14 | `e794a9` | Reject KYC without reason | `POST /admin/kyc/:userId/reject` | Rashed KYC `submitted` | Send `{}` for Rashed (`3ef6ae8e-...`) as Admin | `400` — `"reason is required"` | `400 Bad Request` | Pass |
| A15 | `978a48` | Reject KYC with reason | `POST /admin/kyc/:userId/reject` | Rashed KYC `submitted` | Send `{"reason": "NID unreadable"}` for Rashed | `200` — `status: "rejected"`, `rejectionReason` set | `200 OK` | Pass |
| A16 | `169b90` | Reverse Agent cash-in | `POST /admin/transactions/:id/reverse` | Admin token; `cash_in` `23f6cb74-...` (300,000); after S16–S17 Forkan holds 290,050 | Send POST to reverse `23f6cb74-...` as Admin | `201` (with full balance) / `400` if recipient balance < 300,000 | `400 Bad Request` | **Fail (D-2 / Balance)** |
| A17 | `c98a00` | Reverse same cash-in again | `POST /admin/transactions/:id/reverse` | Follows A16 | Repeat POST to reverse `23f6cb74-...` as Admin | `409` — `"Transaction has already been reversed"` | `400 Bad Request` (cascaded from A16) | **Fail (Cascading)** |
| A18 | `1cd583` | Reverse refund transaction | `POST /admin/transactions/:id/reverse` | Refund `1dd500ee-...` from S17 | Send POST to reverse `1dd500ee-...` as Admin | `400` — `"Only send, cash_in, cash_out and merchant_payment transactions can be reversed"` | `400 Bad Request` | Pass |
| A19 | `564b44` | Reverse unknown transaction | `POST /admin/transactions/:id/reverse` | Admin token | Send POST with `00000000-0000-0000-0000-000000000000` | `404` — `"Transaction not found"` | `404 Not Found` | Pass |
| A19a | `b6cf0d` | Rashed pays Merchant 7,000 | `POST /transactions/merchant-payment` | Rashed balance >= 7,000 | Send `merchantPhone: "01634567892"`, `amount: 7000`, `pin: "12345"` | `201` — `merchant_payment` (`merchantFee: 70`) | `201 Created` | Pass |
| A19b | `b0886b` | Rashed opens dispute | `POST /disputes` | Payment from A19a completed | Send `reason: "not_received"`, `description: "Item never arrived"` | `201` — Dispute `status: "opened"` | `201 Created` | Pass |
| A20 | `9bb0e8` | Review opened dispute | `POST /admin/disputes/:id/review` | Dispute `0514b4c6-...` is `opened` | Send POST as Admin | `200` — `status: "under_review"` | `200 OK` | Pass |
| A21 | `d7fc60` | Review dispute again | `POST /admin/disputes/:id/review` | Dispute `0514b4c6-...` is `under_review` | Repeat POST as Admin | `409` — `"Dispute is not in opened state"` | `409 Conflict` | Pass |
| A23 | `410e2e` | Resolve with invalid decision | `POST /admin/disputes/:id/resolve` | Dispute `under_review` | Send `{"decision": "nonsense", "amount": 100}` | `400` — `"decision must be refund or reject"` | `400 Bad Request` | Pass |
| A24 | `b22676` | Resolve refund without amount | `POST /admin/disputes/:id/resolve` | Dispute `under_review` | Send `{"decision": "refund"}` | `400` — `"amount must be a positive integer (poisha)"` | `400 Bad Request` | Pass |
| A25 | `7e369e` | Resolve reject without note | `POST /admin/disputes/:id/resolve` | Dispute `under_review` | Send `{"decision": "reject"}` | `400` — `"note is required when rejecting"` | `400 Bad Request` | Pass |
| A22 | `c3d0c4` | Resolve dispute with partial refund | `POST /admin/disputes/:id/resolve` | Dispute `under_review`, merchant funded | Send `{"decision": "refund", "amount": 3000, "note": "partial agreed"}` | `200` — `status: "refunded"`, `refundedAmount: 3000`, `refundTransactionId` (`feeReturned: 30`) | `200 OK` | Pass |

---

## 3. Defect Reports

#### Defect D-1 (`dcc843`)

| Field | Details |
|---|---|
| **ID** | `dcc843` *(last 6 digits of `_lab.requestId` from Runner; tx `id: b5856899-482c-49f7-b316-85bb7339e87a`)* |
| **Title** | Customer account can load agent float via Admin endpoint |
| **Severity** | Critical |
| **Test Case No.** | A05 |
| **Flag** | Broken Access Control (Privilege Escalation) |

**Steps to Reproduce**
1. Register Customer Forkan (`10714d98-83b3-446d-bbeb-0f6f39719daa`) and Agent Mizan (`e4a01e84-9f24-40a2-8bde-1d7e75c652cc`), then log in as Customer Forkan.
2. Send `POST /admin/agents/e4a01e84-9f24-40a2-8bde-1d7e75c652cc/float` with Forkan's Bearer token and body `{"amount": 100000}`.

**Expected:** `403 Forbidden` — `{"error": "Only admin accounts can perform this action"}`.

**Actual:** `201 Created` (`841 ms`) — returned `float_load` transaction `b5856899-482c-49f7-b316-85bb7339e87a` (`fromUserId: null`, `toUserId: "e4a01e84-9f24-40a2-8bde-1d7e75c652cc"`, `amount: 100000`, `status: "completed"`, `createdAt: "2026-12-18T00:02:29.958Z"`).

---

#### Defect D-2 (`da89af`)

| Field | Details |
|---|---|
| **ID** | `da89af` *(`_lab.requestId: 77c189d6-72c3-4611-bfd1-20e56fda89af`)*; Runner run: `169b90` (A16), `c98a00` (A17) |
| **Title** | Admin reversal returns 400 "Only send, cash_in, cash_out and merchant_payment transactions can be reversed" on `cash_in` |
| **Severity** | High |
| **Test Case No.** | A16 |
| **Flag** | Root cause of A17 (`c98a00`) cascading 400 in Runner |

**Steps to Reproduce**
1. Log in as Admin (`admin@wallet.lab`).
2. Send `POST /admin/transactions/d79b3f9d-8878-46ca-80cd-9d12d33b5689/reverse` with Admin's Bearer token.

**Expected:** `409 Conflict` — `{"error": "Transaction has already been reversed"}` if already reversed (or `201 Created` on a reversible fresh `cash_in` where the recipient holds sufficient balance).

**Actual:** `400 Bad Request` (`136 ms`) — `{"error": "Only send, cash_in, cash_out and merchant_payment transactions can be reversed", "_lab": {"requestId": "77c189d6-72c3-4611-bfd1-20e56fda89af"}}`. In the Runner execution, A16 (`169b90`) and A17 (`c98a00`) both returned `400 Bad Request`.

---

#### Defect D-3 (`e1a021`)

| Field | Details |
|---|---|
| **ID** | `e1a021` *(`_lab.requestId: f2d65dd6-1d1a-4bb1-b425-79c6b9e1a021`)* |
| **Title** | Customer account can suspend a Merchant via Admin endpoint |
| **Severity** | Critical |
| **Test Case No.** | D4 (`D4 Customer Forkan Suspends Merchant Sultan (expect 403)`) |
| **Flag** | Broken Access Control (Privilege Escalation) |

**Steps to Reproduce**
1. Log in as Customer Forkan (`POST /auth/login`).
2. Send `POST /admin/users/063fe46b-d7e8-4c96-90d5-c498148d0728/status` with Forkan's Bearer token and body `{"status": "suspended"}`.

**Expected:** `403 Forbidden` — `{"error": "Only admin accounts can perform this action"}`.

**Actual:** `200 OK` (`545 ms`) — returned Merchant Sultan Traders (`id: "063fe46b-d7e8-4c96-90d5-c498148d0728"`, `email: "sultan.traders@wallet.test"`, `phone: "01634567892"`, `role: "merchant"`, `status: "suspended"`, `kycStatus: "unverified"`, `tier: "BASIC"`, `_lab.requestId: "f2d65dd6-1d1a-4bb1-b425-79c6b9e1a021"`).

---

#### Defect D-4 (`cfa093da-8a7e-4a35-ac16-17bd86b2f17b`)

| Field | Details |
|---|---|
| **ID** | `b2f17b` |
| **Title** | Customer account can reverse transactions via Admin endpoint |
| **Severity** | Critical |
| **Test Case No.** | E3 (`E3 Customer Tries Admin Transaction Reverse (expect 403)`) |
| **Flag** | Broken Access Control (Privilege Escalation) |

**Steps to Reproduce**
1. Ensure a fresh `cash_in` transaction exists (`19fe2fb0-2741-4b42-a09f-b82e5c981aad`, `150,000` poisha).
2. Log in as Customer Forkan (`POST /auth/login`).
3. Send `POST /admin/transactions/19fe2fb0-2741-4b42-a09f-b82e5c981aad/reverse` with Forkan's Bearer token.

**Expected:** `403 Forbidden` — `{"error": "Only admin accounts can perform this action"}`.

**Actual:** `201 Created` (`397 ms`) — created `reversal` transaction `cfa093da-8a7e-4a35-ac16-17bd86b2f17b` (`status: "completed"`, `fromUserId: "10714d98-83b3-446d-bbeb-0f6f39719daa"`, `toUserId: "e4a01e84-9f24-40a2-8bde-1d7e75c652cc"`, `amount: 150000`, `agentCommission: 750`, `parentTransactionId: "19fe2fb0-2741-4b42-a09f-b82e5c981aad"`, `createdAt: "2026-12-18T00:39:04.771Z"`).
