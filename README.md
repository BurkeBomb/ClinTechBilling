# ClinicalTechBill — Working App (Multi-tariff invoices + Client Message)

This is a working **React + TypeScript + Vite + Tailwind (v4 via Vite plugin) + Firebase Auth + Firestore** app.

## What it can do now
- Email/password **Register + Login**
- Protected routes: `/dashboard`, `/invoices`, `/analytics`
- Firestore invoices: **Create / List / Edit / Status update / Delete**
- **Invoices support multiple tariff line items**
  - Search tariff **code/description** (no values stored/displayed)
  - Add multiple lines, set **qty** and **unit amount** manually
  - App calculates invoice total and saves it as `amount`
- **Client Message** field per invoice (for “please call me / discuss billing”)

## Setup
```bash
npm install
copy .env.example .env
npm run dev
```

Paste Firebase config into `.env`.

## Firebase Console requirements
1) Authentication → Sign-in method → enable **Email/Password**
2) Firestore → Create database

## Firestore model
Invoices stored per-user:
`users/{uid}/invoices/{invoiceId}`

Fields:
- patientName (string)
- status ("draft" | "sent" | "paid")
- tariffItems (array of { code, description, qty, unitAmount })
- amount (number) = sum(qty * unitAmount)
- clientMessage (string | null)
- notes (string) (internal)
- createdAt / updatedAt (serverTimestamp)

## Tariff dataset
Loaded from:
`src/data/gems_2025_clinical_technology.json`

Contains **code + description** (and metadata like conversion/base/units) — **no tariff values**.
Tariffs loaded: 105


## PDF Export
- On the Invoices table, click **PDF** to download a PDF.
- PDF includes: patient, status, ICD-10 codes, line items, totals, and client message.


## Client portal (public link)
- Staff: In **Invoices** table, click **Link**. It creates a token and copies a URL like `/client/<token>`.
- Client: Opens the link and can submit **ICD-10 codes** + a **message**.
- Staff: Click **Pull** to copy client changes into the invoice. Click **Push** to update what the client sees.

## Invoice numbering
- Invoice numbers are auto-generated per user using a Firestore transaction and stored in `invoiceNumber`.
- Counter doc: `users/<uid>/counters/invoices`.

## Branding
- Update `src/config/branding.ts` with your company/practice + bank details.
- Replace the PDF logo by updating `src/assets/logoDataUrl.ts` (base64 PNG data URL).

## Firestore rules
- Use `firestore.rules` from this repo.
- `publicInvoices/<token>` is readable by anyone, and clients can only update `clientMessage`, `icd10Codes`, and `clientUpdatedAt`.


## Auto-sync client changes (Cloud Function)
- Function: `functions/src/index.ts` watches `publicInvoices/{token}`.
- When client saves message/ICD-10, staff invoice is updated automatically (no Pull needed).

### Deploy functions
```bash
firebase login
firebase use --add
cd functions
npm install
npm run build
cd ..
firebase deploy --only functions
```

## Client uploads (Firebase Storage)
- Client portal supports uploading PDFs/images.
- Files stored under: `publicInvoices/<token>/attachments/...`
- Attachment metadata stored at: `publicInvoices/<token>/attachments/<docId>`

### Deploy rules
```bash
firebase deploy --only firestore:rules,storage
```


## Refer to client / On hold
- Staff can mark an invoice as **ON HOLD** with an internal note.
- Use this when billing must be paused to discuss with the client.
- Toggle via **Hold / Clear hold** buttons in the invoices table, or in the invoice form.


## Dashboard claim totals
- Dashboard shows totals grouped by **Client**.
- **Loaded** = claim created in system.
- **Billed** = account number captured + **Submit** pressed.

## New fields
- `clientName`: used for grouping.
- `accountNumber`: internal office field required for billing.
- `submittedAt`: set when Submit is pressed.


## Dashboard: On Hold per client
- Dashboard shows **On Hold** count per client and a total badge.

## Lock editing after billing
- Clicking **Submit** sets `submittedAt` and forces `status = sent` (unless already paid).
- After that, claim is treated as **BILLED** and the **Edit** action is disabled.
- Hold/Clear Hold remains available.


## Dashboard: billed timeframe filter
- Dashboard has a **Billed timeframe** switch: **All time** / **This month**.
- This month uses `submittedAt` (ISO timestamp) to determine billing date.

## Admin: re-open / unsubmit (audit log)
- Add admin emails in `src/config/access.ts`.
- Admins get an **Unsubmit** button for billed claims.
- Unsubmit sets `status = draft` and clears `submittedAt`, unlocking editing.
- Audit logs are written to `users/{uid}/auditLogs`.


## Audit logs page
- Route: `/audit` (admin-only)
- Filters: search, action, date range (all/7d/this month/custom)
- Table view of events with timestamp, action, invoice, actor, reason.
- Admin emails configured in `src/config/access.ts`.


## Audit logs export + security
- Audit page includes **Download CSV** (exports current filtered results).
- Firestore rules enforce:
  - Audit log **read/list** is **admin-only**.
  - Unsubmit (clearing `submittedAt`) requires **admin**.


## Access roles (Firestore)
- Admin list is stored in Firestore: `users/{uid}/settings/access` (`adminEmails: string[]`).
- Admin-only pages/actions:
  - `/audit` Audit Logs
  - Unsubmit (re-open billed claim)
  - `/access` Access settings

## Audit CSV includes client/patient
- CSV now includes **clientName** and **patientName** (joined from invoices by invoiceId).


## Claim detail page
- Route: `/invoices/:id`
- Includes: details editor, discussion thread, attachments upload/share.

## Filters + bulk actions
- Invoices list has search + filter (loaded/billed/hold) + bulk hold/clear hold + CSV export.

## Discussion thread
- Stored at `publicInvoices/{token}/messages`.
- Office can send messages from claim detail.
- Client can reply from the client portal.

## Attachments
- Staff attachments stored at `users/{uid}/invoices/{invoiceId}/attachments` and uploaded to Storage at `users/{uid}/invoices/{invoiceId}/attachments/*`.
- If 'share to client' is enabled, a pointer is created under `publicInvoices/{token}/attachments` and the file download URL is used.

## Light/Dark mode toggle
- Toggle in the top bar.
- Saved in `localStorage` key `ctb-theme`.


---

## Setup (Windows)

See `README-SETUP.md` for step-by-step setup and deploy instructions.
