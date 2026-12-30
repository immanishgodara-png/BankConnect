# BankConnect

A local-first customer, bank-account and document manager built with React, TypeScript, Vite, Dexie (IndexedDB), Tesseract.js and Capacitor.

## Current implementation

- Person profiles (mobile number required; other fields optional)
- Multiple independent bank/loan accounts per person, including KCC, AH, Solar, ATL KCC, Mudra, Car, SHG and custom "Other Account"
- Person-level and account-level document attachments
- Local document storage in IndexedDB; JSON backup and restore
- OCR for image files using Tesseract.js with editable verification fields
- Indian mobile number validation (10 digits starting 6–9), separate account number and IFSC extraction
- Auto Portrait converter outputs a 9:16 image with a blurred background extension and keeps the full original image visible
- Editable message templates and global search
- Optional Supabase auth wiring (not a complete shared-data sync implementation)
- Responsive web UI and Capacitor Android packaging configuration

## Important limitations before real banking use

1. **Cloud sync is not complete.** Supabase sign-in is wired, but multi-user record/document synchronization, conflict resolution, database policies and secure file storage must be implemented and tested before multiple people share records.
2. OCR currently runs on image uploads. PDF OCR is not automatically rendered page-by-page; export PDF pages to images for scanning. Tesseract accuracy varies by image quality, language and document type. Always verify extracted values.
3. Browser IndexedDB is local device/browser storage, not encrypted banking-grade storage. This project is a functional starter, not a certified banking system. Do not enter Aadhaar, full bank credentials or sensitive records until security review, encryption and access controls are added.
4. Auto Portrait creates a separate processed JPEG download. Original uploaded document files remain unchanged.

## Run locally

Requires Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open the local URL shown by Vite.

## Build web

```bash
npm run build
```

Output: `dist/`

## Build Android APK locally

Install Android Studio and Android SDK first.

```bash
npm install
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).

## GitHub Actions APK build

1. Create a GitHub repository and upload this project.
2. GitHub Actions workflow `.github/workflows/android-apk.yml` runs on push.
3. Download the generated `BankConnect-debug-apk` artifact from Actions.
4. The workflow initializes Capacitor Android, builds the web app, syncs Android and assembles a debug APK.

## Optional Supabase environment

Copy `.env.example` to `.env.local` and set:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

Never put a Supabase service-role key in the app. The current Supabase wiring only supports auth sign-in; shared record sync still needs implementation and RLS policies.

## Data model

- `persons`: one row per person
- `accounts`: many accounts per person
- `documents`: documents linked to a person and optionally an account
- `templates`: reusable message templates

All data is local to the browser/app installation. Export backups regularly. A backup JSON includes uploaded document data and may be large; protect it as sensitive data.
