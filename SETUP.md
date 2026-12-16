# CLASS 10th & 12th NOTES — setup & deployment

This is a responsive React + TypeScript + Vite website. The eight PDFs supplied with the project are bundled under `public/pdfs/`, so students can read and download them immediately after deployment. No student account is required.

## 1. Run locally

1. Install Node.js 20 or newer.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and add the Firebase web app values (see below).
5. Run `npm run dev` and open the local URL shown in the terminal.
6. Run `npm run build` before deployment. The production site is created in `dist/`.

The public PDF library works even before Firebase is configured. The private admin login, remote uploads and Firestore-managed notes require Firebase setup.

## 2. Firebase setup (real authentication and storage)

1. Create a project at https://console.firebase.google.com/.
2. Add a Web App and copy its config into `.env` using the variable names in `.env.example`.
3. In **Authentication → Sign-in method**, enable **Email/Password**.
4. In **Authentication → Users**, create the administrator account. Do not create a public student account.
5. Copy the administrator's Firebase Auth UID. In **Firestore Database**, create collection `admins` and a document whose ID is exactly that UID. This document can contain `{ "role": "admin" }`. Only that UID is authorized by the supplied rules.
6. Create Firestore and Storage, then publish `firestore.rules` and `storage.rules` from this project in their respective Firebase Rules tabs.
7. Ensure Storage is enabled and its bucket value in `.env` matches the Firebase project.
8. Restart the dev server after changing `.env`.

Do not put service-account JSON, private keys or admin passwords in frontend code. Firebase web configuration is intended for client use; authorization is enforced by Firestore and Storage rules plus the admin UID allowlist document.

## 3. Deploy

Run `npm run build` and deploy the contents of `dist/` to Firebase Hosting, Netlify, Vercel static hosting, or another static host. Configure SPA fallback to `/index.html` if you use path-based routing; this app uses hash routes (`#/class10`, `#/class12`, `#/admin`) to work on static hosting without rewrite rules.

## 4. Included PDFs

- Class 10th: Science 1, Science 2, Mathematics Part 1 (Algebra), Mathematics Part 2 (Geometry)
- Class 12th: Physics, Chemistry, Biology, Mathematics

Each PDF is listed on its matching class and subject page. The chapter titles are shown as a chapter index and the reader renders the actual PDF pages with PDF.js. The supplied files are complete chapter-wise documents; individual chapters are not split into separate PDF files.

## 5. Admin functions

- `#/admin` is the private admin entry.
- Admin authentication uses Firebase Email/Password.
- Upload PDF writes the PDF to Firebase Storage and its metadata to Firestore.
- Published Firestore notes are added to the public notes library; drafts remain private.
- Manage Notes can delete remote Firebase notes. The eight bundled original PDFs are read-only from the website admin.

## 6. Important production notes

- The initial eight PDFs are static assets and will be publicly downloadable, as requested. Do not place confidential files in `public/pdfs/`.
- Firestore's `downloadEvents` collection records a public download event; implement a trusted Cloud Function or App Check/rate limiting before using event counts as audited analytics. Client-side download counts can be manipulated.
- For large scale uploads, add file size validation, antivirus scanning, App Check, and a trusted Cloud Function to validate and aggregate analytics.
- The admin dashboard does not invent analytics: it displays the real library inventory and the download counter values stored with note records. The monthly chart/analytics pipeline should be connected to trusted event aggregation before production reporting.
- Replace the contact placeholder with a real support email before launch.
