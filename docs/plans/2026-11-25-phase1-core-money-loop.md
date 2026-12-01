# Phase 1 — Core Money Loop Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A pilot-ready system where a verified carrier finds a load within 80 km, bids privately, the shipper awards and pays via Chapa into platform escrow, the driver proves delivery, and funds are released (by confirmation or 48 h auto-release) to the owner minus commission and gateway fees.

**Architecture:** Modular-monolith ASP.NET Core 9 Web API (one project per module boundary via folders + one test project), EF Core on SQL Server with `geography`, Hangfire for timers. Ionic/Angular/Capacitor mobile app with role-based routes. Minimal Angular admin app for verification and settings.

**Tech Stack:** .NET 9, ASP.NET Core, EF Core 9 + NetTopologySuite, SQL Server 2022 (Docker for dev/tests), Hangfire (SQL storage), xUnit + Testcontainers.MsSql + FluentAssertions, Angular 19, Ionic 8, Capacitor 6 (Geolocation, Camera, Push Notifications), ngx-translate, Firebase Cloud Messaging, Chapa REST API, AfroMessage SMS.

**Spec:** `docs/specs/2026-11-25-freight-marketplace-design.md`

## Global Constraints

- Currency ETB, stored as `decimal(18,2)`; distances in km.
- Default search radius **80 km**; auto-release window **48 h**; payment timeout **30 min**; all three admin-configurable via `PlatformSettings`.
- Commission is carrier-side: `payout = bid − commission − gatewayFees`. Shipper pays exactly the bid price. **No Chapa split payments.**
- Commission % snapshotted onto the load at award.
- Bid visible only to: the load's shipper, and members of the bidding carrier who are Owner or have `CanBid`. Enforced in API queries.
- Only `Approved` drivers on `Approved` trucks may view loads or bid.
- Phone numbers revealed to the counterparty only after `AwardedPaid`.
- All money movements written to an append-only `LedgerEntry` table (no UPDATE/DELETE).
- Chapa webhooks verified (HMAC signature) and idempotent by `tx_ref`.
- UI strings via translation keys only; languages in Phase 1: `ti` (default), `en`.
- Every location = point (lat/lng) + `LandmarkText`.

## Review Focus

1. **Duplicate/replayed Chapa webhook** → payment applied once; ledger has one entry. (Task 8 test `Webhook_Replayed_IsIdempotent`)
2. **Shipper awards, then a second award attempt on the same load (double tap / two devices)** → second rejected with 409. (Task 7 test `Award_Twice_Conflict`)
3. **Carrier tries to read another carrier's bid via `GET /loads/{id}/bids`** → only own bid returned. (Task 6 test `Bids_OtherCarrier_SeesOnlyOwn`)
4. **Payment never completes** → after 30 min award reverts, load `Open`, bids intact. (Task 9 test `PaymentTimeout_RevertsAward`)
5. **Confirmation and auto-release race** → exactly one payout. (Task 9 test `ConfirmAndAutoRelease_Race_SinglePayout`)

---

## File Structure

```
freight-app/
  api/
    Freight.Api/                  Program.cs, appsettings, module registration
      Common/                     AppDbContext, Clock, CurrentUser, Errors
      Identity/                   Users, OTP, JWT
      Carriers/                   Carrier, Truck, Driver membership, Documents, Verification
      Loads/                      Load, LoadStatus state machine, geo search
      Bids/                       Bid, visibility queries, net calculator
      Payments/                   Chapa client, Escrow service, Ledger, Payouts, webhooks
      Delivery/                   Pickup, proof of delivery, confirmation
      Notifications/              FCM + SMS senders, NotificationService
      Admin/                      Verification + settings endpoints
      Jobs/                       Hangfire jobs
    Freight.Api.Tests/            mirrors module folders; Testcontainers fixture
  mobile/                         Ionic Angular app (src/app/{auth,shipper,carrier,driver,shared})
  admin/                          Angular admin app (src/app/{verification,settings})
  docker-compose.yml              SQL Server for dev
```

---

### Task 1: Solution skeleton, DB, test fixture

**Files:** Create `api/Freight.sln`, `api/Freight.Api/*`, `api/Freight.Api.Tests/Infrastructure/ApiFactory.cs`, `docker-compose.yml`, `.gitignore`

**Interfaces — Produces:** `AppDbContext`; `IClock { DateTimeOffset UtcNow }` (fake in tests: `FakeClock.Advance(TimeSpan)`); `ApiFactory : WebApplicationFactory<Program>` with `HttpClient AsUser(Guid userId, params string[] roles)`; `PlatformSettings { decimal CommissionPercent=8; int SearchRadiusKm=80; int AutoReleaseHours=48; int PaymentTimeoutMinutes=30 }` (single row).

- [ ] Step 1: `git init`; `dotnet new webapi` + `dotnet new xunit`; add EF Core SqlServer + NetTopologySuite, Hangfire, Testcontainers.MsSql, FluentAssertions.
- [ ] Step 2: Write test `Health_ReturnsOk` (`GET /health` → 200).
- [ ] Step 3: Run `dotnet test` → FAIL.
- [ ] Step 4: Add `/health`, `AppDbContext` with `PlatformSettings` seed, migrations applied on test start against Testcontainers SQL.
- [ ] Step 5: Run `dotnet test` → PASS. Commit `chore: api skeleton and test fixture`.

### Task 2: Identity — phone OTP + email/password, JWT

**Files:** `Identity/*`, `Freight.Api.Tests/Identity/AuthTests.cs`

**Interfaces — Produces:** `POST /auth/otp/request {phone}`; `POST /auth/otp/verify {phone, code} → {accessToken, refreshToken, userId}`; `POST /auth/register {email,password,phone}`; `POST /auth/login`; `POST /auth/refresh`. `ISmsSender.SendAsync(string phone, string text)` (fake in tests captures messages). Roles claim: `Shipper`, `CarrierMember`, `Admin`.

- [ ] Step 1: Tests: `Otp_ValidCode_IssuesTokens`, `Otp_WrongCode_401`, `Otp_SixthRequestWithinHour_429`, `Otp_ExpiresAfter5Min`, `EmailLogin_Works`.
- [ ] Step 2: Run → FAIL.
- [ ] Step 3: Implement with ASP.NET Core Identity; OTP 6 digits, hashed, 5 min TTL, max 5 requests/hour/phone; phone in E.164 `+251…`.
- [ ] Step 4: Run → PASS. Commit.

### Task 3: Carriers, trucks, drivers, documents

**Files:** `Carriers/*`, tests `Carriers/CarrierTests.cs`

**Interfaces — Produces:** entities `Carrier{Id, Name, OwnerUserId}`, `CarrierMember{CarrierId, UserId, IsOwner, IsDriver, CanBid}`, `Truck{Id, CarrierId, Plate, TruckType, CapacityTonnes, Status}`, `Document{Id, SubjectType(Truck|Driver), SubjectId, Kind(Registration|Insurance|License), ExpiresOn, BlobPath, Status}`; `VerificationStatus{Pending, Approved, Rejected}`. Endpoints: `POST /carriers`, `POST /carriers/{id}/trucks`, `POST /carriers/{id}/members {phone, isDriver, canBid}`, `POST /documents` (multipart). `ICarrierAccess.GetBiddingContext(Guid userId) → {CarrierId, CanBid, ApprovedTruckIds, ApprovedDriverIds}`.

- [ ] Step 1: Tests: `OwnerDriver_CreatesCarrierAndTruck`, `NonOwner_CannotAddMember_403`, `Driver_StatusPendingUntilLicenseApproved`, `ExpiredDocument_MakesSubjectNotApproved`.
- [ ] Step 2: Run → FAIL. Step 3: implement (blob storage behind `IFileStore`, local disk in dev). Step 4: PASS. Commit.

### Task 4: Admin verification + settings API and minimal admin app

**Files:** `Admin/*`, `admin/` Angular app (login, verification queue, settings form), tests `Admin/VerificationTests.cs`

**Interfaces — Produces:** `GET /admin/documents?status=Pending`, `POST /admin/documents/{id}/approve`, `POST /admin/documents/{id}/reject {reason}`, `GET/PUT /admin/settings`. All require `Admin` role.

- [ ] Step 1: Tests: `Approve_MakesDriverApproved`, `Reject_RequiresReason`, `NonAdmin_403`, `UpdateSettings_ChangesRadius`.
- [ ] Step 2: FAIL → implement → PASS. Step 3: admin app builds (`ng build`) and lists pending docs against local API. Commit.

### Task 5: Loads + geo search

**Files:** `Loads/*`, tests `Loads/LoadTests.cs`

**Interfaces — Produces:** `Load{Id, ShipperUserId, Pickup: Point, PickupLandmark, Dropoff: Point, DropoffLandmark, CargoType, WeightTonnes, RequiredTruckType, PickupWindowStart/End, TargetPrice?, ShowTargetPrice, BiddingDeadline, Status, AwardedBidId?, CommissionPercentSnapshot?, RowVersion}`; `LoadStatus{Open, AwardPendingPayment, AwardedPaid, InTransit, Delivered, Completed, Cancelled, Expired, Disputed, Refunded}`; `POST /loads`, `GET /loads/{id}`, `GET /loads/nearby?lat&lng&radiusKm?&truckId?`. SRID 4326, spatial index on `Pickup`.

- [ ] Step 1: Tests: `Nearby_Returns79kmLoad_Excludes81km`, `Nearby_SortedByDistance`, `Nearby_UnapprovedDriver_403`, `Nearby_HidesTargetPriceWhenNotShown`, `Nearby_OnlyOpenAndBeforeDeadline`, `Nearby_TruckId_UsesTruckLastLocation`.
- [ ] Step 2: FAIL → implement (`geography::STDistance`, via NTS `IsWithinDistance`) → PASS. Commit.

### Task 6: Bids with privacy and net calculator

**Files:** `Bids/*`, tests `Bids/BidTests.cs`, `Bids/NetCalculatorTests.cs`

**Interfaces — Consumes:** `ICarrierAccess`, `PlatformSettings`. **Produces:** `Bid{Id, LoadId, CarrierId, TruckId, DriverUserId, Price, Note, Status(Active|Withdrawn|Won|Lost)}` unique index `(LoadId, CarrierId) WHERE Status='Active'`; `PUT /loads/{id}/bid` (upsert), `DELETE /loads/{id}/bid`, `GET /loads/{id}/bids` (shipper: all with driver rating placeholder, completed-loads count, verified flag, truck info; carrier: own only); `GET /bids/quote?price=` → `{price, commission, estimatedGatewayFee, net}`. `NetCalculator.Compute(decimal price, decimal commissionPct, GatewayFeeTable fees) → NetQuote`.

- [ ] Step 1: Tests: `Bids_OtherCarrier_SeesOnlyOwn`, `Bid_DriverWithoutCanBid_403`, `Bid_SecondFromSameCarrier_UpdatesExisting`, `Bid_AfterDeadline_409`, `Bid_TruckTypeMismatch_400`, `Quote_20000At8Pct_Net` (expect commission 1600.00; net = 18400.00 − fee), rounding to 2 dp away-from-zero.
- [ ] Step 2: FAIL → implement → PASS. Commit.

### Task 7: Award + Chapa payment initiation

**Files:** `Payments/ChapaClient.cs`, `Payments/EscrowService.cs`, `Payments/Ledger*.cs`, tests `Payments/AwardTests.cs`

**Interfaces — Produces:** `IChapaClient { InitializeAsync(txRef, amount, phone, returnUrl) → checkoutUrl; VerifyAsync(txRef) → ChapaTxStatus; TransferAsync(reference, bankCode, accountNumber, amount) ; RefundAsync(txRef, amount) }` (fake in tests); `Payment{Id, LoadId, TxRef, Amount, Status(Pending|Paid|Failed|Expired)}`; `LedgerEntry{Id, LoadId, Type(ShipperPaid, CommissionEarned, GatewayFee, PayoutSent, Refund), Amount, CreatedAt}`; `POST /loads/{id}/award {bidId}` → `{checkoutUrl}`; load → `AwardPendingPayment`, commission snapshotted.

- [ ] Step 1: Tests: `Award_ByNonShipper_403`, `Award_Twice_Conflict`, `Award_SetsPendingAndSnapshotsCommission`, `Award_ReturnsCheckoutUrl`.
- [ ] Step 2: FAIL → implement (optimistic concurrency via `RowVersion`) → PASS. Commit.

### Task 8: Chapa webhook → AwardedPaid

**Files:** `Payments/WebhookController.cs`, tests `Payments/WebhookTests.cs`

**Interfaces — Produces:** `POST /webhooks/chapa`; on verified success: payment `Paid`, ledger `ShipperPaid`, load `AwardedPaid`, winning bid `Won`, others `Lost`, counterparty phones revealed, `NotificationService.Notify(...)` for winner/losers/shipper.

- [ ] Step 1: Tests: `Webhook_BadSignature_401`, `Webhook_Success_MarksPaid`, `Webhook_Replayed_IsIdempotent`, `Webhook_AmountMismatch_Rejected`, `LosingBidders_NotifiedWithoutPrices`, `Phones_HiddenBeforePaid_VisibleAfter`.
- [ ] Step 2: FAIL → implement (also re-check with `VerifyAsync` before applying) → PASS. Commit.

### Task 9: Delivery, confirmation, auto-release, payout, timeouts

**Files:** `Delivery/*`, `Jobs/*`, `Payments/PayoutService.cs`, tests `Delivery/DeliveryTests.cs`, `Jobs/JobTests.cs`

**Interfaces — Produces:** `POST /loads/{id}/pickup` (assigned driver/owner; → `InTransit`); `POST /loads/{id}/delivered` multipart `{photo, lat, lng, deviceTime}` (→ `Delivered`, stores server time); `POST /loads/{id}/confirm` (shipper; → `Completed`); `POST /loads/{id}/dispute {reason}` (→ `Disputed`, pauses release); `PayoutService.ReleaseAsync(loadId)` — idempotent, writes `CommissionEarned`, `GatewayFee`, `PayoutSent`, calls `TransferAsync` to owner's payout account; jobs `AutoReleaseJob` (Delivered older than 48 h, not Disputed), `PaymentTimeoutJob` (AwardPendingPayment older than 30 min → Open, bids reactivated). `CarrierPayoutAccount{CarrierId, BankCode, AccountNumber}` set by owner via `PUT /carriers/{id}/payout-account`.

- [ ] Step 1: Tests: `Delivered_RequiresPhotoAndGps`, `Confirm_ReleasesPayout_LedgerBalances` (ShipperPaid = Commission + Fee + Payout), `AutoRelease_After48h`, `AutoRelease_NotWhenDisputed`, `ConfirmAndAutoRelease_Race_SinglePayout`, `PaymentTimeout_RevertsAward`, `PayoutFailure_RetriedAndFlagged`.
- [ ] Step 2: FAIL → implement (Hangfire recurring every 5 min; release guarded by DB unique constraint on `PayoutSent` per load) → PASS. Commit.

### Task 10: Notifications (FCM push + SMS)

**Files:** `Notifications/*`, tests `Notifications/NotificationTests.cs`

**Interfaces — Produces:** `NotificationService.Notify(Guid userId, NotificationKind kind, object data)`; `POST /devices {fcmToken}`; kinds: `NewNearbyLoad, NewBid, BidWon, BidLost, PaymentReceived, PickedUp, Delivered, DeliveryConfirmed, PayoutSent, DocumentApproved, DocumentRejected`. SMS also sent for `BidWon, PaymentReceived, PayoutSent`. Text from translation templates in user's language.

- [ ] Step 1: Tests: `BidWon_SendsPushAndSms`, `NewBid_PushOnly`, `NewLoad_NotifiesApprovedDriversWithin80km`.
- [ ] Step 2: FAIL → implement (`IPushSender` FCM HTTP v1, `ISmsSender` AfroMessage) → PASS. Commit.

### Task 11: Mobile app — auth, shell, i18n

**Files:** `mobile/` (Ionic Angular standalone), `src/app/auth/*`, `src/assets/i18n/{ti,en}.json`, `src/app/shared/api.service.ts`

**Interfaces — Produces:** `AuthService { requestOtp(phone), verifyOtp(phone, code), login(email,pw), logout(), user$ }`; HTTP interceptor adding JWT + refresh; role-based route guards `shipperGuard`, `carrierGuard`.

- [ ] Step 1: Unit tests (Jasmine): `AuthService stores tokens on verify`, `interceptor refreshes on 401 once`, `guards redirect by role`.
- [ ] Step 2: FAIL → implement → PASS; `ionic build` succeeds; Android build via `npx cap sync android`. Commit.

### Task 12: Mobile — carrier screens

**Files:** `src/app/carrier/*` (onboarding: carrier/truck/members/documents/payout account; nearby loads list + detail; bid form with live quote; my bids; assigned job: pickup, delivered with camera + GPS)

- [ ] Step 1: Component tests: `bid form shows net from /bids/quote`, `nearby list requests with current GPS and 80 km`, `delivered button disabled until photo taken`.
- [ ] Step 2: FAIL → implement → PASS. Manual check on Android emulator against local API. Commit.

### Task 13: Mobile — shipper screens

**Files:** `src/app/shipper/*` (post load with map pin + landmark, optional target price toggle, deadline; my loads; bids list sortable by price/rating/completed; award → open Chapa checkout in in-app browser; confirm delivery; open dispute)

- [ ] Step 1: Component tests: `bids sort by price asc`, `award opens checkoutUrl`, `confirm shows proof photo and GPS`.
- [ ] Step 2: FAIL → implement → PASS. Manual end-to-end on emulator with Chapa test mode. Commit.

### Task 14: End-to-end pilot run

- [ ] Step 1: API integration test `FullLoop_PostBidAwardPayDeliverConfirm_PayoutCorrect` (fake Chapa) → PASS.
- [ ] Step 2: Manual run in Chapa **test mode**: two phones (shipper, owner-driver), full loop, verify ledger sums.
- [ ] Step 3: Deploy to Azure (App Service container + Azure SQL + Blob); document env vars in `README.md`. Commit.

---

**Deferred to Phase 2/3 plans:** Google sign-in, ratings, disputes admin UI/refunds UI, audit log, document expiry notifications, payout-account 24 h hold, Amharic, offline queue, notification inbox, iOS.
