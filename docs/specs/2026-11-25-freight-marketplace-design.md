# Freight Marketplace for Tigray — Build Prompt / Design Spec

**Date:** 2026-11-25 · **Status:** Draft for approval

## 1. What we're building and why

A real, production marketplace that connects **shippers** (people with loads to move) with **carriers** (truck owners and their drivers) in **Tigray, Ethiopia**. Shippers post loads; verified carriers nearby bid; the shipper awards a bid and pays through the app; the platform holds the money until delivery is confirmed, keeps a commission, and pays the rest to the carrier.

**Success:** shippers find a trustworthy truck quickly at a fair price; drivers find nearby work and are reliably paid; the platform earns commission on every completed load.

**Anti-goals (failure even if it "works"):**
- Drivers not getting paid, or money stuck with no way to resolve it.
- Bid prices leaking to competing carriers.
- An app that fails on weak networks or low-end Android phones.
- Unverified drivers carrying cargo.

## 2. Market constraints

- **Currency:** Ethiopian birr (ETB). **Distances:** kilometers.
- **Languages:** Tigrinya (default, Ge'ez script), Amharic, English. All UI strings localized; no hard-coded text.
- **Connectivity:** intermittent. Cache the last load list; queue actions (bids, status updates, photos) offline and sync when reconnected; show clear "offline / pending" states.
- **Offline rules (builder call):** queued actions are re-validated by the server on sync; stale ones (e.g. a bid on a load already awarded) are rejected and the user is told. Proof-of-delivery stores both device and server timestamps plus GPS.
- **Devices:** low-end Android first (small bundle, few heavy animations, compressed photo uploads); iOS secondary.
- **Addresses:** many places lack street addresses — every location is a map pin **plus** a free-text landmark description.
- **Payments:** no Stripe/PayPal. Use **Chapa** (Ethiopian gateway: telebirr, CBE Birr, M-Pesa, banks, cards).
- **Licensing (assumed):** the platform operator holds the required license to hold customer funds in escrow. Shipper payments are collected into the platform's own account and held there until release; Chapa is used for collection and payouts.
- **Legal (flag, not build):** Ethiopia's 2024 personal data protection law may restrict storing data abroad — confirm with counsel; keep the system host-portable.

## 3. Users and roles

| Role | What they do |
|---|---|
| **Shipper** | Individual or business; a verified phone is enough to post loads; admins can suspend shippers. Posts loads, sees bids on own loads, awards, pays, confirms delivery, rates carrier. Businesses may upload a trade license for a "Verified business" badge. |
| **Carrier** | The business entity owning trucks (one person or a fleet). |
| **Owner** (carrier role) | Manages trucks and drivers, places bids, receives **all payouts**. |
| **Driver** (carrier role) | Drives assigned loads, updates status, uploads proof of delivery. Owner can grant **"can bid"** permission. |
| **Owner-driver** | One person with both roles (the common single-truck case). |
| **Admin** (platform staff) | Verification, disputes, refunds, commission settings, user suspension, oversight. |

A user may be both a shipper and part of a carrier.

## 4. Sign-in

- **Phone number + SMS one-time code** (primary).
- **Google** sign-in.
- **Email + password.**
- A user can link several methods to one account. JWT access tokens + refresh tokens.

## 5. Verification (carriers)

- **Owner/carrier:** business info; per truck: registration (libre), insurance, truck type, capacity (tonnes), plate number, photos.
- **Driver:** driver's license.
- Documents have expiry dates. Admin approves/rejects with a reason.
- **Only approved drivers on approved trucks can see loads and bid.** An expired document automatically suspends bidding for that driver/truck until a new one is approved. Notify ~14 days before expiry.

## 6. Loads

A shipper posts:
- Pickup and drop-off: map pin + landmark text.
- Cargo type (e.g. grain, cement, livestock, building materials, other), weight (t), required truck type.
- Pickup date and time window.
- Photos and notes.
- **Optional target price** (ETB) — shipper chooses per load whether to show it.
- **Bidding deadline** (editable); shipper may award earlier.

**Load lifecycle:**
`Draft → Open → Awarded (payment pending) → Awarded–Paid → In transit → Delivered (awaiting confirmation) → Completed`
Side states: `Cancelled`, `Expired` (deadline passed, no award), `Disputed`, `Refunded`.

## 7. Finding loads

- Drivers see **Open** loads within **80 km** (admin-configurable) of their current GPS location, sorted by distance, filterable by truck type / cargo / date.
- An owner not in a truck can search around one of their trucks' last known locations, or a chosen point.
- Only loads matching the carrier's verified truck types/capacity are biddable.
- Geospatial search uses SQL Server `geography` with a spatial index.

## 8. Bidding

- One active bid per carrier per load; editable or withdrawable until award.
- Each bid names a **truck and a driver**, a price (ETB), and an optional note.
- The bidder sees their net before submitting: *"Bid ETB 20,000 → you receive ETB 18,400 after 8% fee."*
- **Privacy:** a bid is visible only to the bidding carrier (owner + drivers with bid permission) and the load's shipper. Enforced in the API, not just the UI.
- Shipper sees every bid with: price, driver name, **verified badge**, truck type and capacity, **rating (stars + count)**, **completed loads**. Sort by price, rating, completed loads.
- On award, losing bidders are told only that the load closed.
- Phone numbers of shipper and driver are revealed to each other only after payment.

## 9. Payments and escrow

1. Shipper awards a bid → pays the full amount immediately via Chapa. Load = `Awarded–Paid`. If payment fails or is abandoned (timeout, e.g. 30 min), the award is undone and bidding reopens.
2. Driver marks **picked up / in transit**.
3. At drop-off, driver uploads a **proof-of-delivery photo**; app records GPS and timestamp.
4. Shipper confirms delivery → funds released: commission retained, remainder paid out to the **owner's** telebirr or bank account via Chapa transfers.
5. If the shipper doesn't respond within **48 hours** (configurable), funds auto-release.
6. Either party can **open a dispute** before release; funds freeze until an admin resolves it (release, partial, or refund).

- **Money model (builder call, resolved):** no Chapa split payments. The shipper pays exactly the awarded bid price; the full amount lands in the platform's account; on release the platform sends `bid − commission` to the owner via Chapa transfers. Commission is carrier-side only. **Chapa processing and payout fees are also deducted from the carrier's payout** (`payout = bid − commission − gateway fees`). The pre-bid "you receive" figure must include an estimate of these fees (admin-configurable fee table), and the final payout statement shows each deduction.
- **Refunds:** use Chapa's refund API where the payment method supports it; otherwise admin issues a manual transfer, recorded in the ledger.
- **Disputes** can be opened by either party from `Awarded–Paid` until funds are released; an open dispute pauses the auto-release timer.
- **Reassignment:** before pickup, the owner may swap to another verified driver/truck of the same carrier; the shipper is notified. Ratings attach to the driver who actually delivered.
- **Payout account:** belongs to the owner only. Adding or changing it needs an SMS code and puts a 24-hour hold on payouts to the new account, with admin notified.
- Commission: percentage set by admin (global; per-load snapshot stored at award time).
- All money movements recorded in an append-only **ledger**. Webhooks from Chapa are verified and idempotent. Failed payouts retried by background job and surfaced to admins.
- Shipper cancellation before pickup: refund rules to be set by admin policy (builder: implement refund as admin action; automated cancellation fees are out of scope for v1).

## 10. Ratings

- After completion, shipper rates the driver 1–5 + optional comment; driver rates the shipper 1–5 + comment.
- Ratings aggregate per driver (and per carrier) and per shipper.

## 11. Notifications

- **Push (Firebase Cloud Messaging):** new nearby load, new bid, bid won/lost, payment received, picked up, delivered, delivery confirmed, payout sent, dispute updates, document expiring/approved/rejected.
- **SMS fallback** for critical events (award, payment, payout, OTP) via an Ethiopian SMS provider (e.g. AfroMessage).
- In-app notification inbox.

## 12. Admin web panel

Separate Angular web app for staff:
- Verification queue (documents, approve/reject).
- Disputes: view load, photos, GPS evidence; release / partial / refund.
- Loads and payments overview; ledger; failed payouts.
- Settings: commission %, search radius, auto-release window.
- Users: search, suspend, reinstate. Audit log of admin actions.

## 13. Architecture (chosen: Option A)

- **Mobile:** Ionic + Angular + Capacitor (Android first, iOS). Role-based screens for shipper / owner / driver. Geolocation, camera, push via Capacitor plugins. Local cache (e.g. Capacitor SQLite/Storage) + offline action queue.
- **Admin:** separate Angular web app.
- **API:** single .NET 9 ASP.NET Core Web API, modular monolith with clear modules: Identity, Carriers & Verification, Loads, Bids, Payments & Ledger, Ratings, Notifications, Admin. EF Core.
- **Background jobs:** Hangfire (auto-release, payment timeouts, document expiry, payout retries, notification fan-out).
- **Database:** SQL Server with `geography` columns and spatial indexes.
- **Files:** photos/documents in blob storage (Azure Blob), private with short-lived signed URLs.
- **Hosting:** Azure (South Africa North or UAE North), containerized so it can move to Ethiopian hosting.
- **Approaches considered:** (A) modular monolith — chosen for simplicity at launch; (B) microservices — rejected as too much operational overhead before real traffic; (C) admin inside the mobile app — rejected for security.

## 14. Security & quality

- Authorization enforced server-side on every load/bid/payment endpoint (bid privacy is critical).
- Rate limiting on OTP and login. HTTPS only. Secrets in Key Vault.
- Automated tests for: bid visibility rules, payment state machine, commission math, auto-release, geo search.
- Structured logging and error monitoring.

## 15. Launch: small pilot, phased

Pilot scale: a few dozen carriers and shippers around Mekelle. Size hosting small (single API instance, basic SQL tier); keep it horizontally scalable later.

- **Phase 1 — core money loop:** sign-in (phone OTP + email; Google can follow), carrier/truck/driver setup and admin verification (minimal admin screens), post loads, 80 km search, bidding with privacy, award + Chapa payment, escrow, delivery proof, confirmation, 48 h auto-release, payouts, ledger, push + SMS for critical events, Tigrinya/English.
- **Phase 2 — trust & operations:** ratings, full admin panel (disputes UI, refunds, settings, audit log), document expiry automation, payout-account change hold, Amharic, Google sign-in.
- **Phase 3 — field robustness:** offline cache and action queue, notification inbox, iOS release.

## 16. Out of scope for v1

Live in-transit map tracking · in-app chat · multi-stop loads · invoices/tax documents · automated cancellation fees.

## 16. Left to the builder

Exact DB schema, API routes, UI layout and styling, library choices within the stack, SMS provider choice, project/folder structure.

## 17. References

- Chapa transfers (payouts, incl. telebirr): https://developer.chapa.co/docs/transfers
- Chapa webhooks: https://developer.chapa.co/docs/webhooks/
- AfroMessage (Ethiopian SMS): https://shega.co/news/afromessage-is-rising-as-ethiopias-sms-powerhouse
