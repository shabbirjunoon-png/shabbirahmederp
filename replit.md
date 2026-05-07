# Shabbir ERP

Full ERP/ledger mobile app for business accounting — Flutter (primary deliverable) + legacy Expo reference app.

## Run & Operate

### Flutter ERP App (primary)
- Location: `shabbir_erp_flutter/`
- `flutter pub get` — install dependencies (run once after cloning)
- `flutter run -d android` — run on Android device/emulator
- `flutter run -d ios` — run on iOS
- `flutter build apk --release` — release APK
- Required: Firebase credentials (see `shabbir_erp_flutter/FIREBASE_SETUP.md`)

### Node/TypeScript (monorepo — legacy/reference only)
- `pnpm --filter @workspace/api-server run dev` — API server
- `pnpm run typecheck` — full typecheck
- `pnpm --filter @workspace/db run push` — DB migrations

## Stack

### Flutter ERP App
- Flutter 3.x, Dart 3
- State: `provider` (ChangeNotifier)
- Local DB: `sqflite` (SQLite — fully offline)
- Auth: Firebase Auth (Google Sign-In + Phone OTP)
- Fonts: `google_fonts` package → `GoogleFonts.inter()` (zero setup, no font files needed)
- Backup: Google Drive API (`googleapis`), local share (`share_plus`)
- PDF: `pdf` + `printing` packages
- Security: Custom 3×3 pattern lock (drag gesture), stored in SharedPreferences

### Node/TypeScript (monorepo)
- pnpm workspaces, Node.js 24, TypeScript 5.9
- Express 5, PostgreSQL + Drizzle ORM, Zod, esbuild

## Where things live

```
shabbir_erp_flutter/           # Flutter ERP app (primary deliverable)
├── lib/
│   ├── main.dart               # Entry + AppRoot (auth + pattern lock routing)
│   ├── firebase_options.dart   # Placeholder — fill with flutterfire configure output
│   ├── constants/app_colors.dart
│   ├── models/                 # Party, StockItem, Transaction (SQLite ↔ Dart)
│   ├── providers/erp_provider.dart  # All state + CRUD + stock delta
│   ├── services/               # DB, Auth, Backup, PDF, Security
│   ├── screens/                # 10 screens + 3 sheets
│   ├── widgets/                # app_header, erp_bottom_sheet, cards, pattern_input
│   └── utils/format.dart       # formatCurrency, formatDate, balanceLabel
├── FIREBASE_SETUP.md           # Step-by-step Firebase + Drive API setup
├── SETUP.md                    # Quick-start guide
├── pubspec.yaml                # All Flutter dependencies
└── android/app/
    ├── build.gradle            # com.shabbir.erp namespace
    └── google-services-placeholder.json   # Replace with real google-services.json

artifacts/shabbir-erp/         # Original Expo/RN app (reference — do not modify)
artifacts/api-server/          # Express API (for future server features)
```

## Architecture decisions

- Flutter over React Native for better performance and native UI fidelity
- `google_fonts` package (not local font files) — Inter loaded automatically, zero user setup
- `sqflite` SQLite for 100% offline-first — no server dependency for core data
- `provider` (not Riverpod/Bloc) for simplicity matching original RN Context model
- Stock delta recalculated in-place in ERPProvider on add/edit/delete — no separate stock table
- Balance computed on-the-fly: opening balance + all transactions — no cached column
- `txTypes` defined once in `models/transaction.dart` — all screens import from there
- Pattern lock: min 4 dots, stored as dash-separated index string in SharedPreferences

## Product

- **Parties** — customer/supplier ledger, real-time balance (receivable/payable/advance)
- **Inventory** — stock items with automatic qty delta on Sale/Purchase vouchers
- **Vouchers** — Sale, Purchase, Receipt, Payment; item/qty/rate/date/remarks
- **Party Detail** — date-range filtered ledger with running balance + PDF export
- **Trial Balance** — all parties grand total + PDF export
- **Khata Book** — daily journal grouped by date; cash-in/out totals; type + preset filters
- **Reports** — monthly metrics (sales/purchases/receipts/payments), top receivables
- **Settings** — pattern lock (set/change/disable), local backup, Google Drive backup/restore
- **Auth** — Firebase Google Sign-In + Phone OTP (Pakistani numbers)

## User preferences

- Colors: primary=#1E1B4B, accent=#FBBF24, background=#f8fafc — must match original exactly
- Font: Inter via `google_fonts` package — no file downloads required
- Firebase: user must run `flutterfire configure` or fill `firebase_options.dart` manually per FIREBASE_SETUP.md

## Gotchas

- `firebase_options.dart` has labeled placeholders — app won't build until real values are filled
- `android/app/google-services.json` must be the real file (remove placeholder JSON)
- `ios/Runner/GoogleService-Info.plist` must be added after iOS Firebase app setup
- Google Drive backup requires Drive API enabled in Google Cloud Console + `drive.file` scope
- The Expo/Node workflows in Replit fail — they are unrelated legacy apps; ignore those errors
- Flutter cannot run inside Replit preview — build and run on a local machine with Flutter installed

## Pointers

- Firebase setup: `shabbir_erp_flutter/FIREBASE_SETUP.md`
- Original Expo app (reference): `artifacts/shabbir-erp/`
- Firebase Console: https://console.firebase.google.com/
- Google Fonts (Inter): loaded automatically via `google_fonts` package
