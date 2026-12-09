# SpendSense

**A personal finance companion that explains where your money goes and why your spending changes.**

Most expense trackers stop at "you spent $1,240 this month." SpendSense aims to work like a personal financial analyst: it finds what changed, explains the reason in plain language, and keeps your data private.

> *"Dining is up 24% vs. this point last month (+$86). You made 8 more dining purchases, mostly on weekends."*

**Status:** design phase. The MVP design is in [docs/DESIGN.md](docs/DESIGN.md), and implementation is starting. The setup commands below describe the intended workflow and will work once the project is scaffolded.

---

## Features

### MVP

- **Fast manual entry.** Enter the amount first; the category is suggested from the merchant. Supports tags, notes and transfers between accounts.
- **Receipt scanning, entirely on your device.** Photograph a receipt or choose one from your library. On-device text recognition extracts the merchant, date, total and tax and suggests a category. Fields it isn't sure about are flagged for you to check. If a receipt can't be read, you fill in the details yourself.
- **Recurring transactions.** Rent, salary and subscriptions are added automatically.
- **Overview dashboard.** Balance, income against expenses, net cash flow, spending by category, recent activity.
- **Budgets.** Monthly overall and per-category limits, with progress and a month-end projection at your current pace.
- **Spending insights.** Rule-based analytics show category changes (and whether you bought more often or spent more each time), unusual transactions, and budget pace.
- **Works offline.** Entries and receipt scans work without a connection and sync later.

### Planned

Savings goals, subscription detection, a monthly report, a financial timeline, CSV export, and a biometric app lock.

---

## Privacy by design

- **Receipt images never leave your phone.** Text recognition runs on the device. Images are deleted after use unless you choose to keep one. Kept images stay on the device only, with location data removed.
- **Raw receipt text is never stored.** Only the fields you confirm are saved.
- **No AI or cloud processing of your financial data.** Insights come from deterministic calculations running in the app.
- **Your data is yours.** Firestore Security Rules restrict all data to its owner, and you can delete your account and all its data from inside the app.

---

## Tech stack

| Layer | Technology |
| --- | --- |
| App | React Native, Expo (development builds), Expo Router, TypeScript |
| Styling | NativeWind |
| State | Zustand (UI state); Firestore listeners through repositories (data) |
| Validation | Zod |
| Backend | Firebase (Spark plan): Authentication, Cloud Firestore, Crashlytics, through React Native Firebase |
| On-device OCR | ML Kit Text Recognition (Apple Vision fallback on iOS) |
| Charts | Victory Native |
| Testing | Jest, React Native Testing Library, Firebase Emulator Suite |

### Notable engineering decisions

- **Money is stored as integer cents.** No floating-point rounding errors.
- **Transfers are their own type.** Moving money between accounts never counts as spending.
- **Timezone-aware months.** Every transaction stores `localDate` and `monthKey`, so a purchase at 11 pm on Nov 30 belongs to November.
- **Pure TypeScript core.** The receipt parser, analytics and domain logic have no React Native or Firebase dependencies, so they are fully unit-tested.
- **No server required.** Everything runs on Firebase's free tier, with validation enforced by Security Rules and offline-safe batched writes.

See [docs/DESIGN.md](docs/DESIGN.md) for the full architecture, data model, receipt pipeline and insight rules.

---

## Getting started

### Prerequisites

- Node.js LTS and npm
- macOS with **Xcode** (for the iOS Simulator)
- **Android Studio** with an Android Emulator image
- **Java 17+** (for the Firebase Emulator Suite)
- Firebase CLI: `npm install -g firebase-tools`
- A Firebase project on the free Spark plan, with **Email/Password** authentication and **Cloud Firestore** enabled

No paid Apple or Google developer accounts are needed. Development runs on simulators and emulators.

### Setup

```bash
git clone <repo-url> SpendSense
cd SpendSense
npm install
```

1. In the Firebase console, register an iOS app and an Android app using the bundle identifier and package name from `app.config.ts`.
2. Download `GoogleService-Info.plist` and `google-services.json` into the project root. Both are git-ignored.
3. Build and run a development build:

```bash
npx expo run:ios       # builds and launches in the iOS Simulator
npx expo run:android   # builds and launches in the Android Emulator
```

### Using the Firebase emulators

```bash
firebase emulators:start --only auth,firestore
```

Set `EXPO_PUBLIC_USE_EMULATORS=true` in `.env.local` to point the app at the local emulators.

### Testing receipt scanning on the simulators

The iOS Simulator has no camera. Drag sample receipt images onto the Simulator window to add them to Photos, then use **Scan receipt → Choose from library**. The same works on the Android Emulator through its file and photo import.

---

## Scripts

| Command | Description |
| --- | --- |
| `npm test` | Unit tests (domain, analytics, receipt parser) |
| `npm run test:rules` | Firestore Security Rules tests against the emulator |
| `npm run parser:report` | Per-field receipt parser accuracy over test fixtures |
| `npm run typecheck` | TypeScript check |
| `npm run lint` | ESLint |

---

## Project structure

```text
app/            Expo Router screens (tabs: Overview, Transactions, Budgets, Insights, Settings)
src/domain/     Types, Zod schemas, money & date utilities (pure TS)
src/analytics/  Aggregations and insight rules (pure TS)
src/receipt/    On-device text recognition + receipt parser
src/data/       Firestore repositories
src/features/   UI components by feature
src/stores/     Zustand stores
tests/rules/    Security Rules tests
docs/           Design documentation
```

---

## Roadmap

- [ ] Week 1: Project setup, auth, Security Rules and tests, on-device OCR spike
- [ ] Week 2: Accounts, categories, transaction add/edit/delete
- [ ] Week 3: Receipt scanning flow
- [ ] Week 4: Recurring transactions, parser accuracy suite
- [ ] Week 5: Dashboard and budgets
- [ ] Week 6: Insights, account deletion, polish
- [ ] Later: Savings goals, subscription detection, monthly report, timeline, CSV export

---

## License

[Apache License 2.0](LICENSE)
