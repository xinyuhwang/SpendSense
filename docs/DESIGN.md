# SpendSense — Design Document

| | |
|---|---|
| **Status** | Draft v1 — MVP design |
| **Last updated** | 2026-12-09 |
| **Platforms** | iOS and Android (React Native + Expo) |
| **Backend** | Firebase, free Spark plan |

---

## 1. Overview

SpendSense is a personal finance app that explains **where money goes and why spending patterns change**, instead of only reporting totals. It should feel like a personal financial analyst rather than a spreadsheet on a phone.

Users record transactions in two ways:

1. **Manual entry**: a fast form in which the amount comes first and the category is suggested from the merchant.
2. **Receipt scanning**: the user photographs or picks a receipt image. Text recognition (OCR) runs entirely **on the device** and proposes the merchant, date, total, tax and category. The user confirms the result or fills in what couldn't be read.

Deterministic analytics turn those transactions into a dashboard, budget tracking and plain-language insight cards.

### 1.1 Goals

- A polished, well-engineered portfolio project that could support real users.
- Privacy by design: receipt images and financial data never go to third-party services.
- Correct money handling: integer cents, no double-counted transfers, month boundaries that respect the user's timezone.
- Everything runs on free tiers (Firebase Spark, local simulator and emulator builds).

### 1.2 Non-goals (MVP)

- Bank syncing (Plaid and similar) and CSV import.
- Multiple currencies. The MVP is **USD only**.
- Cloud or LLM processing of any kind, including receipt parsing, AI assistant and generated summaries.
- Receipt line-item extraction.
- Shared or household accounts.
- Web or desktop clients.

---

## 2. Key decisions

| # | Decision | Rationale |
|---|---|---|
| D1 | **React Native + Expo (development builds)** | One codebase for iOS and Android. Development builds are needed for the native modules below. |
| D2 | **React Native Firebase** (not the Firebase JS SDK) | Native SDKs give Firestore offline persistence on disk. The JS SDK keeps its cache only in memory on React Native. |
| D3 | **Firebase Spark (free) plan** | No cost. Consequences: **no Cloud Functions and no Cloud Storage** (§3). All logic runs on the client, enforced by Security Rules. |
| D4 | **Strictly on-device receipt OCR** | Privacy, offline support, zero cost. When parsing fails, the user enters the details (§8.5). |
| D5 | **Receipt images are not kept by default** | They can contain personal data. If the user opts in, the image is saved **only on the device**, with metadata stripped. It is never uploaded. |
| D6 | **USD only; money as integer cents** (`amountMinor`) | Avoids floating-point errors. `currency: "USD"` is a literal type to leave room for more currencies later. |
| D7 | **`transfer` is its own transaction type** | Prevents transfers and credit-card payments from counting as spending. |
| D8 | **`localDate` + `monthKey` stored on every transaction** | Month boundaries follow the user's timezone and make queries cheap. |
| D9 | **Pure TypeScript domain, analytics and receipt modules** | No React Native or Firebase imports, so they are unit-testable with Jest and portable to a backend later. |
| D10 | **Firestore listeners behind repositories; Zustand for UI state only** | Firestore already caches and pushes updates. TanStack Query would duplicate that. |
| D11 | **Email/password authentication only for MVP** | Works on simulators with no paid accounts. Adding Google sign-in would also require Sign in with Apple for the App Store, which needs a paid Apple Developer account. |
| D12 | **Free simulators and emulators for development** | iOS Simulator and Android Emulator via local builds (`expo run:*`). No paid developer accounts needed yet. |

---

## 3. Constraints and their consequences

### 3.1 Firebase Spark plan

| Spark limitation | Consequence for SpendSense |
|---|---|
| No Cloud Functions | No trusted server code. Validation lives in **Security Rules**. Recurring transactions are generated **on the client** (§9). Account deletion runs on the client (§12). |
| No Cloud Storage (new default buckets require the Blaze plan) | Receipt images are never uploaded. The opt-in "keep image" option stores the image **locally only** (§8.6). |
| Firestore free quota (about 50K reads, 20K writes, 20K deletes per day; 1 GiB stored) | Plenty for development and a small user base. Queries are always scoped to a month or range. Listeners are not attached to whole collections without need. |

Firebase Authentication (email/password) and Crashlytics are available on Spark.

**Upgrade path:** moving to Blaze later enables Cloud Functions for scheduled recurrences, server-side account deletion and optional cloud features, without changing the data model.

### 3.2 Simulators only (no physical devices yet)

| Constraint | Consequence |
|---|---|
| The iOS Simulator has no camera | Scanning must support **picking an image from the photo library**. Sample receipts are dragged into the Simulator's Photos app. The image picker is a first-class input on both platforms, not just a fallback. |
| Android Emulator camera is virtual | Use photo-library import for test fixtures. Camera capture is a nice-to-have during development. |
| Native document scanners (VisionKit / ML Kit Document Scanner) may not run on simulators | MVP uses `expo-image-picker` (camera + library) rather than a document-scanner UI. A scanner can be added once real devices are available. |
| ML Kit on Apple Silicon iOS simulators has had architecture-support issues | OCR sits behind a `TextRecognizer` interface. **Week 1 spike:** confirm ML Kit runs on the iOS Simulator. If not, implement the iOS side with Apple's Vision framework (`VNRecognizeTextRequest`) in a small local Expo module. |

---

## 4. Scope and roadmap

### 4.1 MVP (about 6 weeks, solo)

| Week | Deliverables |
|---|---|
| 1 | Expo + development build on both simulators; React Native Firebase; email/password auth; Firestore emulator; Security Rules with tests; **OCR spike on iOS Simulator** |
| 2 | Accounts; categories (seeded defaults + custom); transaction add/edit/delete; transaction list with month filter and search |
| 3 | Receipt flow: pick or capture image → on-device OCR → parser → review screen → save; temporary-file cleanup |
| 4 | Recurring transactions (generated on the client); parser fixture tests and accuracy report |
| 5 | Overview dashboard; monthly and per-category budgets with progress |
| 6 | Analytics module; insight cards; empty states; account deletion; polish |

### 4.2 Later

- Savings goals and milestones
- Subscription detection
- Monthly report screen
- Financial timeline
- CSV export
- Biometric app lock
- Tap-to-assign OCR lines on the review screen
- Receipt line items
- Blaze plan: optional cloud features, possibly an opt-in LLM assist (would need a separate privacy review)

---

## 5. Architecture

```mermaid
flowchart TB
  subgraph Device
    UI["UI — Expo Router screens<br/>features/*"]
    Stores["Zustand stores<br/>(UI state, filters, drafts)"]
    Hooks["Data hooks<br/>useTransactions(monthKey)…"]
    Repo["Repositories<br/>(Firestore reads/writes, converters)"]
    Domain["domain/ — types, Zod schemas, money & date utils"]
    Analytics["analytics/ — aggregations & insight rules"]
    Receipt["receipt/ — TextRecognizer + parser"]
    OCR["Native OCR<br/>(ML Kit / Apple Vision)"]
    Cache[("Firestore offline cache")]
    Files[("App sandbox files<br/>(opt-in receipt images)")]
  end
  subgraph Firebase["Firebase (Spark)"]
    Auth["Authentication"]
    FS[("Cloud Firestore<br/>+ Security Rules")]
  end

  UI --> Stores
  UI --> Hooks --> Repo --> Cache <--> FS
  UI --> Analytics --> Domain
  UI --> Receipt --> OCR
  Receipt --> Domain
  Repo --> Domain
  UI --> Files
  UI --> Auth
```

### 5.1 Layering rules

- `domain/`, `analytics/` and `receipt/parser` are **pure TypeScript**. They must not import `react-native`, `expo-*` or `@react-native-firebase/*`. A lint rule enforces this.
- UI components never call Firestore directly. They go through hooks backed by repositories.
- Every write is validated with Zod in the repository before it reaches Firestore. Security Rules validate again on the server.
- Zustand holds only short-lived UI state: filters, the selected month, drafts, the receipt review session. Firestore data is not copied into Zustand.

### 5.2 Project structure

```
app/                          Expo Router routes
  (auth)/sign-in.tsx, sign-up.tsx
  (tabs)/index.tsx            Overview
  (tabs)/transactions.tsx
  (tabs)/budgets.tsx
  (tabs)/insights.tsx
  (tabs)/settings.tsx
  transaction/new.tsx
  transaction/[id].tsx
  receipt/scan.tsx            pick / capture
  receipt/review.tsx          confirm extracted fields
src/
  domain/                     types, Zod schemas, money.ts, dates.ts  (pure)
  analytics/                  aggregations, insight rules              (pure)
  receipt/
    parser/                   receipt text → fields + confidence       (pure)
    recognizer/               TextRecognizer interface + native impls
  data/                       repositories, Firestore converters
  features/                   UI components grouped by feature
  stores/                     Zustand stores
  lib/                        firebase init, logging
firestore.rules
firestore.indexes.json
firebase.json
tests/rules/                  Security Rules tests (emulator)
docs/DESIGN.md
```

### 5.3 Libraries

| Concern | Library |
|---|---|
| App framework | Expo (development builds), Expo Router, TypeScript |
| Firebase | `@react-native-firebase/app`, `/auth`, `/firestore`, `/crashlytics` (modular API) |
| Styling | NativeWind |
| UI state | Zustand |
| Validation | Zod |
| Charts | Victory Native (Skia) |
| Image input | `expo-image-picker` |
| Image processing | `expo-image-manipulator` (resize, re-encode to strip metadata) |
| Files | `expo-file-system` |
| OCR | ML Kit Text Recognition (e.g. `@react-native-ml-kit/text-recognition`); Apple Vision fallback on iOS if needed |
| Tests | Jest, React Native Testing Library, `@firebase/rules-unit-testing` |

---

## 6. Data model

### 6.1 Conventions

- **Money:** `amountMinor` is a positive integer number of cents. The direction comes from `type`. Formatting happens only in the UI.
- **Dates:** `localDate` is `"YYYY-MM-DD"` in the device timezone when the transaction was entered. `monthKey` is `"YYYY-MM"`. Timestamps (`createdAt`, `updatedAt`) are for auditing only, never for bucketing.
- **IDs:** Firestore auto-IDs, except recurring transactions, which use deterministic IDs (§9).
- **Deletes:** hard deletes. The UI offers "Undo" by keeping the deleted document in memory for a few seconds.
- **Ownership:** all data lives under `users/{uid}`. Ownership comes from the path, so documents don't need a `userId` field.

### 6.2 Collections

```
users/{uid}                       profile + settings (single doc)
users/{uid}/accounts/{accountId}
users/{uid}/categories/{categoryId}
users/{uid}/transactions/{transactionId}
users/{uid}/recurrences/{recurrenceId}
users/{uid}/budgets/{budgetId}
```

### 6.3 Types

```ts
type Cents = number; // integer

interface UserProfile {
  displayName?: string;
  currency: "USD";
  timezone: string;               // IANA, e.g. "America/New_York"
  onboardingCompleted: boolean;
  createdAt: Timestamp;
}

interface Account {
  id: string;
  name: string;                   // "Chase Checking"
  kind: "checking" | "savings" | "credit_card" | "cash";
  openingBalanceMinor: Cents;     // may be negative for credit cards
  balanceMinor: Cents;            // maintained with increments (§6.5)
  archived: boolean;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

interface Category {
  id: string;
  name: string;                   // "Food & Dining"
  kind: "expense" | "income";
  icon: string;
  color: string;
  isDefault: boolean;             // seeded categories can be hidden, not deleted
  hidden: boolean;
}

interface Transaction {
  id: string;
  type: "income" | "expense" | "transfer";
  amountMinor: Cents;             // > 0
  currency: "USD";
  accountId: string;              // source account for transfers
  transferAccountId?: string;     // required when type === "transfer"
  categoryId?: string;            // required for income/expense
  merchant?: string;
  note?: string;
  tags: string[];
  localDate: string;              // "2026-12-09"
  monthKey: string;               // "2026-12"
  source: "manual" | "receipt" | "recurring";
  recurrenceId?: string;
  receipt?: {
    taxMinor?: Cents;
    parseStatus: "parsed" | "partial" | "failed";
    fieldsEdited: string[];       // fields the user corrected, for accuracy metrics
  };
  createdAt: Timestamp;
  updatedAt: Timestamp;
}

interface Recurrence {
  id: string;
  template: Pick<Transaction,
    "type" | "amountMinor" | "accountId" | "transferAccountId" |
    "categoryId" | "merchant" | "note" | "tags">;
  frequency: "weekly" | "monthly" | "yearly";
  interval: number;               // every N periods
  anchorDay?: number;             // day of month for monthly (1–31, clamped)
  startDate: string;              // "YYYY-MM-DD"
  endDate?: string;
  nextDate: string;               // next occurrence not yet generated
  active: boolean;
}

interface Budget {
  id: string;
  categoryId: string | null;      // null = overall monthly budget
  limitMinor: Cents;
  period: "monthly";
  startMonth: string;             // "YYYY-MM"; applies from this month on
  alertThresholds: number[];      // e.g. [0.8, 1.0]
}
```

### 6.4 Queries and indexes

| Screen | Query | Index |
|---|---|---|
| Transactions (month) | `transactions where monthKey == M orderBy localDate desc, createdAt desc` | Composite: `monthKey ASC, localDate DESC, createdAt DESC` |
| Dashboard / insights | `transactions where monthKey in [M, M-1, M-2]` | Single field (automatic) |
| Account history | `transactions where accountId == A orderBy localDate desc` | Composite: `accountId ASC, localDate DESC` |
| Recurrences due | `recurrences where active == true` | Single field |

Search on the transactions screen (merchant, note, tags) is done **on the client** over the loaded month or range. Firestore has no full-text search, and a personal dataset is small.

### 6.5 Account balances

`balanceMinor` is updated in the **same `writeBatch`** as the transaction write, using `FieldValue.increment()`:

| Operation | Balance effect |
|---|---|
| Create expense | `account -= amount` |
| Create income | `account += amount` |
| Create transfer | `from -= amount`, `to += amount` |
| Edit | Reverse the old effect, then apply the new effect (one batch) |
| Delete | Reverse the effect |

Batched writes (unlike `runTransaction`) work **offline** and are applied atomically when the device syncs. A **"Recalculate balance"** action in account settings rebuilds `balanceMinor` from `openingBalanceMinor` plus history, as a safety net.

---

## 7. Security Rules

With no Cloud Functions, Security Rules are the only server-side enforcement. They must:

1. Restrict every document under `users/{uid}` to `request.auth.uid == uid`.
2. Validate shape and types on every create and update.
3. Reject unknown fields (`keys().hasOnly([...])`).

Sketch for transactions:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{db}/documents {
    function isOwner(uid) { return request.auth != null && request.auth.uid == uid; }

    match /users/{uid} {
      allow read, write: if isOwner(uid);

      match /transactions/{txId} {
        allow read, delete: if isOwner(uid);
        allow create, update: if isOwner(uid) && validTransaction(request.resource.data);
      }
      // accounts, categories, recurrences, budgets: same pattern with their own validators
    }

    function validTransaction(d) {
      return d.keys().hasOnly(['type','amountMinor','currency','accountId','transferAccountId',
                               'categoryId','merchant','note','tags','localDate','monthKey',
                               'source','recurrenceId','receipt','createdAt','updatedAt'])
        && d.type in ['income', 'expense', 'transfer']
        && d.amountMinor is int && d.amountMinor > 0 && d.amountMinor < 100000000
        && d.currency == 'USD'
        && d.localDate is string && d.localDate.matches('^[0-9]{4}-[0-9]{2}-[0-9]{2}$')
        && d.localDate.matches(d.monthKey + '-[0-9]{2}')
        && d.source in ['manual', 'receipt', 'recurring']
        && d.tags is list && d.tags.size() <= 20
        && (d.type == 'transfer'
              ? d.transferAccountId is string && d.transferAccountId != d.accountId
              : d.categoryId is string)
        && (!('merchant' in d) || (d.merchant is string && d.merchant.size() <= 120))
        && (!('note' in d) || (d.note is string && d.note.size() <= 1000));
    }
  }
}
```

Rules are tested against the **Firestore emulator** with `@firebase/rules-unit-testing`. The tests cover cross-user reads and writes, missing or extra fields, floating-point amounts, mismatched `monthKey`, and invalid transfers.

> Rules cannot check business invariants that span documents, such as whether a balance matches its history. Because every user can only touch their own data, a bad write can only affect that user's own records. The "Recalculate balance" action covers balance drift.

---

## 8. Receipt pipeline (on-device only)

### 8.1 Flow

```mermaid
flowchart LR
  A["Pick from library<br/>or capture photo"] --> B["Normalize image<br/>(resize, re-encode)"]
  B --> C["On-device OCR<br/>→ text lines + boxes"]
  C --> D["Parser<br/>→ fields + confidence"]
  D --> E{"Confidence?"}
  E -- "all fields high" --> F["Review screen<br/>(pre-filled)"]
  E -- "some fields low" --> G["Review screen<br/>(low fields flagged / empty)"]
  E -- "no usable text" --> H["Manual entry form<br/>with image shown for reference"]
  F --> I["User confirms"]
  G --> I
  H --> I
  I --> J["Save transaction<br/>source = receipt"]
  J --> K["Delete temp image<br/>(unless user opted to keep)"]
```

Nothing in this flow uses the network. It works fully offline.

### 8.2 OCR abstraction

```ts
interface TextLine { text: string; box: { x: number; y: number; w: number; h: number } }

interface TextRecognizer {
  recognize(imageUri: string): Promise<TextLine[]>;
}
```

Implementations: `MlKitRecognizer` (Android, and iOS if the week-1 spike passes) and `VisionRecognizer` (iOS fallback). A `FixtureRecognizer` returns stored text for tests and demos.

### 8.3 Parser

`parseReceipt(lines: TextLine[], today: string): ParsedReceipt` is a pure function.

```ts
interface ParsedField<T> { value: T | null; confidence: number /* 0–1 */; sourceLine?: number }

interface ParsedReceipt {
  merchant: ParsedField<string>;
  date: ParsedField<string>;          // "YYYY-MM-DD"
  totalMinor: ParsedField<number>;
  taxMinor: ParsedField<number>;
  subtotalMinor: ParsedField<number>;
  suggestedCategoryId: ParsedField<string>;
}
```

| Field | Heuristics | Confidence signals |
|---|---|---|
| **Merchant** | Top 1–3 non-numeric lines. Skip address, phone and URL patterns. Match against a bundled known-merchant list (normalized, fuzzy). | Known-merchant match → high. Plausible first line → medium. |
| **Date** | Regexes for `MM/DD/YYYY`, `MM/DD/YY`, `YYYY-MM-DD`, `Mon DD, YYYY`. Prefer US order. Reject future dates and dates more than a year old. Prefer dates near the top or near a time pattern. | One plausible candidate → high. Several candidates → medium. |
| **Total** | Amounts on lines matching `TOTAL`, `BALANCE DUE`, `AMOUNT DUE`, `GRAND TOTAL`. **Exclude** `SUBTOTAL`, `TOTAL SAVINGS`, `CHANGE`, `TIP`. If several remain, take the last one or the largest. | `subtotal + tax ≈ total` (±1¢) → very high. Keyword match only → medium. Largest amount on the receipt only → low. |
| **Tax** | Amounts on lines matching `TAX`, `SALES TAX`, `HST/GST` | Checksum passes → high |
| **Category** | Merchant → category map, then keyword rules (`grocery`, `pharmacy`, `fuel`…) | Map hit → high. Keyword → medium. None → null. |

**Thresholds:** confidence ≥ 0.8 means pre-filled. 0.5–0.8 means pre-filled and flagged "Please check". Below 0.5 the field is left empty and marked required.

### 8.4 Review screen

- Shows the receipt image at the top (it can be zoomed) and the editable fields below.
- Low-confidence fields are visually flagged. The user must actively confirm the total.
- Before saving, a **duplicate check** looks for an existing transaction with the same amount, a date within ±1 day and a similar merchant. If one exists, the screen offers "This looks like an existing entry".
- Fields the user changed are recorded in `receipt.fieldsEdited`. This measures parser accuracy in real use without storing receipt contents.

### 8.5 Failure handling ("ask the user")

| Situation | Behavior |
|---|---|
| OCR returns no text or very little | "We couldn't read this receipt." The **manual form** opens with the image visible for reference and the date defaulting to today. |
| Some fields missing | The review screen is pre-filled with what was found. Missing fields are empty and required. |
| Total ambiguous | Show the top 2–3 candidate amounts as chips the user can tap to choose, plus a free-text field. |
| OCR throws (native error) | Log to Crashlytics (no receipt content), show the manual form. |

Later improvement: **tap-to-assign**, where the user taps a recognized line on the image to set it as the merchant, date or total.

### 8.6 Privacy handling

1. **No upload, ever.** Receipt images and OCR text never leave the device.
2. **Temporary files are deleted** right after the transaction is saved or discarded, including the picker's cache copy. They are not left for the operating system to clean up.
3. **Raw OCR text is not stored.** Only the confirmed fields are saved.
4. **Opt-in "Keep receipt image"** (off by default, per transaction or as a setting):
   - The image is re-encoded with `expo-image-manipulator`, which removes metadata such as location, and is downscaled.
   - It is saved to the app sandbox as `receipts/{transactionId}.jpg`. It is **device-local and not synced**, which the UI states clearly.
   - It is deleted when the transaction is deleted, when the account is deleted, or when the app is uninstalled.
5. Crash logs and analytics never include receipt text, merchants or amounts.

### 8.7 Accuracy measurement

- `src/receipt/parser/__fixtures__/` holds **synthetic or anonymized** receipt text with expected JSON. Real personal receipts are never committed.
- `npm run parser:report` prints per-field accuracy (exact match) over the fixtures. **MVP target:** total ≥ 90%, date ≥ 85%, merchant ≥ 75% on clean receipts.

---

## 9. Recurring transactions (generated on the client)

Without Cloud Functions, recurrences are **materialized when the app opens and when it returns to the foreground**:

1. Load active recurrences where `nextDate <= today`.
2. For each due occurrence, `set()` a transaction with the **deterministic ID** `rec_{recurrenceId}_{YYYY-MM-DD}`, then advance `nextDate`. Both writes go in one batch together with the balance increments.
3. Deterministic IDs make this **idempotent**: if two devices or a retry generate the same occurrence, they write the same document instead of a duplicate.
4. Generation is capped at 24 occurrences per recurrence per run, in case a user returns after a long gap.
5. Monthly dates clamp to the last day of the month (an anchor of 31 gives Feb 28/29, Apr 30…).

Consequence: if the user doesn't open the app, recurrences don't appear until the next launch. This is acceptable because nothing reads the data while the app is closed.

---

## 10. Analytics and insights

All analytics live in `src/analytics/`. They are pure functions over `Transaction[]`, so the same code could later run in Cloud Functions.

### 10.1 Dashboard metrics

- Income, expenses and net cash flow for the selected month (transfers excluded).
- Spending by category, plus the change against last month.
- Daily cumulative spending for this month, with last month's line for comparison.
- Budget progress per category and overall, projected to month end at the current pace.
- Total balance across non-archived accounts (credit cards count as liabilities).
- Recent transactions.

### 10.2 Insight rules (MVP)

Each rule returns structured facts. The UI renders them from templates, so no LLM is involved.

```ts
type Insight =
  | { kind: "category_change"; categoryId: string; pct: number; deltaMinor: number;
      driver: "frequency" | "ticket_size" | "both"; countDelta: number;
      weekendShare?: number; topMerchant?: string }
  | { kind: "unusual_transaction"; transactionId: string; categoryId: string;
      typicalMinor: number }
  | { kind: "budget_pace"; budgetId: string; projectedMinor: number; limitMinor: number }
  | { kind: "net_cash_flow"; netMinor: number; prevNetMinor: number };
```

| Rule | Logic | Noise guards |
|---|---|---|
| **Category change** | Compare this month (so far, same-day-of-month cutoff) with the same period last month. Break the change into **frequency** (count change) and **ticket size** (change in average amount). Report the weekend share of the increase and the top merchant contributing to it. | \|Δ\| ≥ $25 **and** \|Δ%\| ≥ 20% **and** ≥ 3 transactions in either period |
| **Unusual transaction** | Modified z-score using the median and median absolute deviation of the category's last 90 days; flag if > 3.5. | ≥ 5 past transactions in the category |
| **Budget pace** | Projected spend = spent ÷ days elapsed × days in month | Only after day 5 of the month |
| **Net cash flow** | This month against last month | Only when both months have income recorded |

Example rendering: *"Dining is up 24% vs. this point last month (+$86). You made 8 more dining purchases, mostly on weekends."*

**Empty state:** comparison insights need a previous month with data. Until then the screen shows *"Insights unlock after your first full month. Keep logging!"* along with a progress indicator.

### 10.3 Later

Subscription detection (same merchant, amount within ±10%, interval of about 7, 30 or 365 days, ≥ 3 occurrences), monthly report, timeline.

---

## 11. Offline behavior

- React Native Firebase keeps the Firestore cache on disk. Reads come from the cache when offline.
- All writes use `set`, `update` or `writeBatch` (never `runTransaction`), so they queue offline and sync later.
- Receipt OCR and parsing are fully on-device and work offline.
- The UI shows a subtle "Pending sync" badge on documents with `metadata.hasPendingWrites`.
- Sign-up and sign-in require a network connection.

---

## 12. Account lifecycle

**Sign-up:** create the user document with defaults, seed the default categories, then run account onboarding (create the first account with an opening balance).

**Account deletion** (required by both app stores; runs on the client because Spark has no Cloud Functions):
1. Re-authenticate, because Firebase requires a recent login to delete a user.
2. Delete every document in each subcollection, in batches of up to 500.
3. Delete `users/{uid}`.
4. Delete local receipt images and local preferences.
5. `auth().currentUser.delete()`.

If step 5 fails after the data is gone, the user is left with an empty account that they can delete again. This is acceptable.

**Later:** CSV export of transactions through the system share sheet.

---

## 13. Testing strategy

| Layer | Tooling | What is covered |
|---|---|---|
| Domain / money / dates | Jest | Cents arithmetic, `monthKey` derivation, timezone edges, recurrence date math (month-end clamping, leap years) |
| Receipt parser | Jest + fixtures | Per-field extraction, confidence, checksum, edge cases (SUBTOTAL vs TOTAL, tips, multiple dates); accuracy report |
| Analytics | Jest | Each insight rule, including noise guards and empty data |
| Repositories | Jest + Firestore emulator | Batch writes keep balances consistent across create, edit and delete |
| Security Rules | `@firebase/rules-unit-testing` + emulator | Ownership, validation, rejected shapes |
| UI | React Native Testing Library | Forms, review screen flagging, empty states |
| Manual | iOS Simulator + Android Emulator | Receipt flow with sample images, offline mode |

**CI (GitHub Actions):** typecheck, lint, Jest, and rules tests against the emulator on every push and pull request.

---

## 14. Security and privacy summary

- All user data is under `users/{uid}`. Access is enforced by Security Rules, not by the UI.
- There is no third-party data sharing: no analytics SDKs beyond Crashlytics, and crash logs contain no financial content.
- Receipt images stay on the device and are opt-in to keep. OCR text is never stored.
- Users can delete their account and all their data from inside the app.
- A privacy policy will be written before any store submission. It will describe the data stored in Firestore, on-device OCR, local receipt images and Crashlytics.
- Later: an optional biometric app lock (`expo-local-authentication`).

---

## 15. Risks and open questions

| Risk | Impact | Mitigation |
|---|---|---|
| ML Kit doesn't run on the Apple Silicon iOS Simulator | Blocks iOS receipt testing | Week-1 spike; Apple Vision fallback behind `TextRecognizer` |
| Parser accuracy too low on real receipts | Users fall back to manual entry; the feature feels broken | Confidence flags, candidate chips, manual fallback, fixture-driven iteration, real-device testing before launch |
| Users stop logging after a few weeks | Insights become meaningless | Fast quick-add, recurring transactions, receipt scanning; later, gentle reminders through local notifications |
| Balance drift from the client-maintained increments | Incorrect balances | Atomic batches; "Recalculate balance"; repository tests |
| Spark quota exhausted if usage grows | Writes fail | Scoped queries; monitor usage; upgrade path to Blaze |
| Recurring transactions only appear when the app opens | Slight delay in data | Acceptable for MVP; scheduled Cloud Function after moving to Blaze |

**Open questions**
- Should savings goals move into the MVP, or stay in "Later"?
- Which default category set? (Proposed: Food & Dining, Groceries, Transport, Housing, Utilities, Shopping, Entertainment, Health, Subscriptions, Travel, Education, Personal Care, Gifts, Fees, Other; income: Salary, Freelance, Refunds, Other.)
