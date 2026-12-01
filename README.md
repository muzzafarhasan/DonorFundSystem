# Donation POS — Offline Till & Thermal Receipts

A single-page, offline-first donation collection register for charity booths, fundraisers and
collection desks. Register donors, take cash and cheque donations, print 58 mm / 80 mm thermal
receipts, run a cash till with a Z-report, and back everything up as JSON — with no internet,
no account, no build step and no server-side code.

Everything is plain **HTML + CSS + vanilla JavaScript**. There are no frameworks, no bundlers,
no package installs and **no CDN dependencies**: the app renders and works with the network
cable unplugged.

---

## Contents

- [Quick start](#quick-start)
- [Install as an app (PWA)](#install-as-an-app-pwa)
- [Offline behaviour](#offline-behaviour)
- [Feature tour](#feature-tour)
- [Thermal printing guide](#thermal-printing-guide)
- [Till sessions & Z-report maths](#till-sessions--z-report-maths)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Data, storage & privacy](#data-storage--privacy)
- [Backup, restore & export](#backup-restore--export)
- [Data model](#data-model)
- [Receipt numbering & duplicate detection](#receipt-numbering--duplicate-detection)
- [Project structure](#project-structure)
- [Customising](#customising)
- [Troubleshooting](#troubleshooting)
- [Browser support](#browser-support)
- [Manual smoke test](#manual-smoke-test)
- [Limitations](#limitations)

---

## Quick start

The app is a static folder. There is nothing to compile and nothing to install.

**Option A — just open it**

```
double-click index.html
```

The full app runs: donors, donations, till, receipts, printing, backup and restore all work.
Data is saved on the device. The only thing a `file://` URL cannot do is *install* the app or
register a service worker — that is a browser security rule, not an app limitation.

**Option B — serve the folder (required for install / service worker)**

Any static file host works. Pick whichever you already have:

| Environment | Command / action |
| --- | --- |
| VS Code | Live Server extension → “Open with Live Server” |
| Node | `npx serve .` |
| PHP | `php -S localhost:8080` |
| Static hosting | Upload the folder to Netlify, GitHub Pages, Cloudflare Pages, S3, nginx, Apache… |

Then open `http://localhost:8080` (or your HTTPS URL). The **Install app** button in the header
becomes usable.

> No Python, Node or PHP code ships with this project. Those commands are only examples of
> static servers you may already have — the app itself never executes them.

---

## Install as an app (PWA)

1. Serve the folder over **HTTPS** or **http://localhost** (see above).
2. Open the app once so the service worker can cache the shell.
3. Click **Install app** in the header.

If the browser does not offer a prompt, click **Install app** anyway — it opens an install
diagnostics panel that checks each requirement live:

- secure context (HTTPS or localhost)
- service worker registered and controlling the page
- `manifest.json` reachable and parseable
- 192 px and 512 px icons present
- browser install prompt received
- whether the app is already running installed

The panel also offers **Repair offline cache** (unregisters workers, clears caches, re-registers,
reloads) and **Reload & retry**.

Manual alternatives:

- **Chrome / Edge (desktop):** address-bar install icon, or menu → *Install app*
- **Android Chrome:** menu → *Add to Home screen* / *Install app*
- **iOS / iPadOS Safari:** Share → *Add to Home Screen*
- **Already installed:** the header button reads *Installed* and the app opens standalone

---

## Offline behaviour

| Layer | Behaviour |
| --- | --- |
| App shell | `sw.js` precaches `index.html`, `manifest.json` and icons |
| Navigations | Network-first, falling back to the cached shell when offline |
| Other assets | Cache-first, then network, with successful responses cached |
| Data | IndexedDB, with automatic `localStorage` fallback |
| Status | Header badge flips **Online / Offline**; an amber banner appears offline |

Nothing in the app requests a remote resource at runtime. Fonts are system fonts, icons are
inline SVG / emoji, and all logic lives in `index.html`.

Cache versioning: bump `CACHE` in `sw.js` (for example `donation-pos-offline-v5`) whenever you
edit the shell, then reload. Old caches are purged on activation.

---

## Feature tour

### Dashboard
Today's collected total, open-till sales split by cash and cheque, donor count, all-time active
total, a seven-day bar chart, quick actions and the six most recent receipts. Tap any receipt to
open its detail drawer.

### Quick Donate (POS)
- Large amount display with a 12-key pad (`7 8 9 / 4 5 6 / 1 2 3 / . 0 ⌫`)
- Quick-amount presets that **add** to the amount — tap `+500` twice for 1,000
- **Drag presets to reorder them**; the order is saved to config
- Donor search by name, phone or donor code — or leave empty for **Walk-in (anonymous)**
- Purpose: General, Building, Event, Zakat, Other (free text)
- Payment mode: **Cash** or **Cheque**
- Notes field (use it for cheque numbers)
- **Collect & Print** saves the donation, then offers Print, Preview and Next donation
- If no till session is open you get a warning and can still record with an override

### Donors
Searchable registry with per-donor gift count and total. Add, edit and delete donors
(deletion is undoable from the toast). Opening a donor shows contact details, total donated,
active gift count, last gift date and full donation history.

### Donations
Full receipt ledger with:

- live search across donor, receipt number and purpose
- date-from / date-to, payment mode, purpose and status filters
- sortable columns (receipt, date, donor, amount) with direction toggle
- **saved views** — name the current filter set, reapply it from a chip, delete it
- **bulk selection** with bulk void and *export selected as CSV*
- filtered totals that always **exclude voided receipts**
- row actions: reprint, void, restore
- detail drawer with a live receipt preview

### Till Register
Open a session with a cashier name and opening float. While open you get live cash and cheque
totals, expected drawer cash, manual **Cash in** / **Cash out** movements with reasons, a
movement log and the session's receipts. Closing prompts for the counted cash, shows the
variance live as you type, and produces a printable **Z-report**. Closed sessions are listed
with a balanced / variance badge and reopenable reports.

### Settings
Organisation identity (name, registration number, phone, address, logo upload up to 300 KB),
currency, default cashier, thermal paper size, receipt prefix, footer text, verification-link
toggle and base URL. Plus data tools: backup JSON, restore JSON, export all donations as CSV,
reset demo data, and wipe everything (type `WIPE` to confirm).

### Cross-cutting
Toasts with undo, detail drawers, modals, optimistic mutations with rollback on write failure,
empty states, loading states, custom-styled scrollbars, reduced-motion support, and a mobile
bottom navigation bar with a raised primary action.

---

## Thermal printing guide

Printing uses `window.print()` with an isolated print stylesheet — the most reliable
cross-device method. Only the hidden `#receipt` element is visible during printing.

### Paper sizes

| Paper | Page size | Columns | Printable width |
| --- | --- | --- | --- |
| 58 mm | `58mm auto` | 32 monospace characters | 48 mm |
| 80 mm | `80mm auto` | 48 monospace characters | 72 mm |

The `@page` rule is injected dynamically because CSS variables are not valid inside `@page`
descriptors. Character pitch is a physical 1.5 mm, matching ESC/POS Font A at 203 dpi, so lines
stay aligned on both widths.

### Receipt preview controls

The preview is a live paper mock-up with a permanently visible control column:

| Control | Effect |
| --- | --- |
| Paper size | 58 mm ↔ 80 mm, re-flows to 32 / 48 columns |
| Copies | 1–4 sheets, stacked with cut marks |
| Font scale | 80 %–140 % of the base pitch |
| Ink density | Light / Normal / Dark |
| Show logo | Toggles the organisation logo block |
| Verification link | Toggles the printed verification URL |
| Footer text | Toggles the configured footer |
| Cut marks | Toggles ✂ separators between copies |
| Reset | Restores every control to config defaults |
| Copy text | Copies the plain-text receipt to the clipboard |
| Print | Sends the current configuration to the print dialog |

### Printer setup

**In the print dialog choose: your thermal printer · margins `None` · scale `100 %` ·
headers/footers off.**

- **Android + Chrome:** pair a Bluetooth 58 mm / 80 mm printer through a system print service,
  or use *Save as PDF* to test alignment.
- **Desktop:** install the printer's driver; set the paper size to 58 mm or 80 mm roll.
- **Test without hardware:** print to PDF and check that no line wraps unexpectedly.

### Receipt contents

Organisation header (optional logo), receipt number, date/time, cashier, donor name and code,
purpose, payment mode, notes, boxed total, **amount in words** using Indian numbering
(Lakh / Crore, currency-aware minor units), optional verification link, footer, and a
`*** VOID ***` banner with reason for voided receipts. Z-reports print on the same paper.

---

## Till sessions & Z-report maths

```
expected drawer = opening float + cash in − cash out + cash sales
variance        = counted cash − expected drawer
```

- **Cash sales** = active `Cash` donations attached to this session
- **Cheques never enter the drawer** — they are reported separately
- **Voided donations are excluded** from every total and from the Z-report
- A variance of `0` shows a **Balanced** badge; anything else is flagged amber

Worked example: open with 500, collect 1,000 cash, cash-out 100, count 1,400 → variance 0.

---

## Keyboard shortcuts

Available on the Quick Donate screen while focus is outside a text field:

| Key | Action |
| --- | --- |
| `0`–`9` | Append digit to the amount |
| `.` | Decimal point (max 2 decimals) |
| `Backspace` | Delete last character |
| `Esc` | Clear the amount |
| `Enter` | Collect & print |
| `Esc` (in a modal/drawer) | Close it |

---

## Data, storage & privacy

- **Storage key space:** `config`, `donors`, `donations`, `tillSessions`
- **Engine:** IndexedDB (`donation-pos-offline` / `kv`), falling back to `localStorage`
  (`dp:` prefix) when IndexedDB is unavailable; the active engine is shown in the footer
- **Money:** stored as **integer paise/cents**, formatted only for display
- **Timestamps:** ISO 8601 strings; date grouping and receipt dates use booth-local time
- **Reads:** an in-memory cache avoids repeated IndexedDB round-trips
- **Privacy:** all data stays on the device. No network calls, no analytics, no telemetry.
  Clearing browser storage for the origin deletes the data — keep JSON backups.

The app opens with believable seeded records (6 donors, 12 receipts, one closed and one open
till session) so the workflow is explorable immediately. Use **Settings → Wipe all data** or
**Reset demo data** to start from your own figures.

---

## Backup, restore & export

### Backup (JSON)

Downloads `donationpos-backup-YYYYMMDD-HHmmss.json`:

```json
{
  "app": "DonationPOS",
  "schema": 2,
  "exportedAt": "2026-12-01T14:05:30.000Z",
  "counts": { "donors": 6, "donations": 12, "tillSessions": 2 },
  "data": {
    "config": {},
    "donors": [],
    "donations": [],
    "tillSessions": []
  }
}
```

### Restore

Pick a JSON file. The app validates the envelope (a bare `{config, donors, donations,
tillSessions}` object is also accepted), rejects malformed records, normalises sequence
counters and amounts, shows the record counts, and asks for confirmation before
**overwriting all current data**. Sequence counters are restored too, so numbering continues
correctly.

### CSV export

Available for the filtered view, the bulk selection, or all donations. Columns:

```
receiptNo, date, donorName, purpose, paymentMode, amount,
currency, status, voidReason, cashier, tillSessionId
```

Amounts are exported in major units with two decimals.

---

## Data model

```jsonc
// config
{
  "orgName": "Al-Noor Welfare Trust",
  "address": "12 Shahrah-e-Quaid, Karachi",
  "phone": "+92 21 3456 7890",
  "regNo": "REG-KHI-2019-0442",
  "logoDataUrl": "",
  "currency": "PKR",
  "paperSize": "58",              // "58" | "80"
  "receiptPrefix": "RCPT",
  "footerText": "JazakAllah Khair — your gift changes lives.",
  "enableQR": true,               // prints the verification link
  "qrBaseUrl": "https://alnoor.example.org/verify/",
  "cashierName": "Ayesha Khan",
  "nextDonorSeq": 7,
  "nextReceiptSeq": 13,
  "quickAmounts": [100, 500, 1000, 2500, 5000],
  "savedViews": []
}
```

```jsonc
// donors[]
{
  "id": "d1",
  "donorCode": "DNR-2026-0001",
  "name": "Imran Sheikh",
  "phone": "+923001234567",
  "email": "imran@example.com",
  "address": "Block 4, Gulshan",
  "notes": "Prefers evening pickup",
  "createdAt": "2026-10-22T10:00:00.000Z",
  "updatedAt": "2026-11-04T09:12:00.000Z"   // present after an edit
}
```

```jsonc
// donations[]
{
  "id": "don7",
  "receiptNo": "RCPT-20261201-0007",
  "donorId": "d1",                // null for walk-in
  "donorName": "Imran Sheikh",    // snapshot, survives donor deletion
  "amount": 150000,               // paise
  "purpose": "Zakat",
  "paymentMode": "Cash",          // "Cash" | "Cheque"
  "notes": "",
  "cashier": "Ayesha Khan",
  "tillSessionId": "t-open",      // null when recorded outside a session
  "createdAt": "2026-12-01T10:25:00.000Z",
  "status": "active",             // "active" | "void"
  "voidReason": "",
  "voidedAt": "..."               // present when voided
}
```

```jsonc
// tillSessions[]
{
  "id": "t-open",
  "openedBy": "Ayesha Khan",
  "openedAt": "2026-12-01T09:00:00.000Z",
  "openingCash": 50000,
  "cashIn": 20000,
  "cashOut": 5000,
  "closedBy": null,
  "closedAt": null,
  "expectedClosingCash": null,
  "actualClosingCash": null,
  "variance": null,
  "status": "open",               // "open" | "closed"
  "transactions": [
    { "type": "in",  "amount": 20000, "reason": "Float top-up",  "at": "..." },
    { "type": "out", "amount": 5000,  "reason": "Receipt rolls", "at": "..." }
  ]
}
```

---

## Receipt numbering & duplicate detection

**Receipt numbers** — `{prefix}-YYYYMMDD-####`, e.g. `RCPT-20261201-0007`.
The counter is global (`config.nextReceiptSeq`) and is incremented **before** the donation is
written: a crash mid-save can leave a numbering *gap* but can never produce a *duplicate*
receipt number.

**Donor codes** — `DNR-YYYY-####` from `config.nextDonorSeq`, assigned once and never reused.

**Duplicate detection** — on save, phone and email are compared against existing donors:

- phone: digits only, last 10 compared, so `+92 300 1234567` matches `03001234567`
- email: trimmed and lowercased
- matches produce an inline warning naming the existing donors; the button becomes
  **Save anyway**, and editing any field re-arms the check

---

## Project structure

```
.
├── index.html            # entire app: markup, styles, logic (ES module, inline)
├── manifest.json         # PWA manifest: name, icons, shortcuts, standalone display
├── sw.js                 # service worker: precache, offline fallback, cache versioning
├── icons/
│   ├── icon.svg          # general icon
│   ├── icon-192.svg      # 192 × 192 install icon
│   └── icon-512.svg      # 512 × 512 install / splash icon
└── README.md
```

No `package.json`, no lockfile, no build output, no server scripts.

---

## Customising

| What | Where |
| --- | --- |
| Palette | `:root` custom properties at the top of `index.html` — deep ledger green field, warm paper neutrals, amber / acid-green / electric-blue / magenta accents, semantic success-warning-danger-info tones |
| Seed records | `seedData()` in `index.html` |
| Storage namespace | `DB_NAME`, `STORE`, and the `dp:` localStorage prefix |
| Cache version | `CACHE` in `sw.js` — bump on every shell change |
| App name / colours | `manifest.json` (`name`, `short_name`, `theme_color`, `background_color`) |
| Purposes | the `#purpose` select in `screenDonate()` |
| Currencies | the `cur` array in `screenSettings()` and `CUR_WORDS` for amount-in-words |
| Receipt layout | `buildReceipt()`; Z-report layout in `buildZReport()` |
| Column widths | `applyPaperSize()` and the print rules in the stylesheet |

---

## Troubleshooting

**Install button does nothing / no prompt**
You are on `file://` or a non-secure origin. Serve the folder over HTTPS or `localhost`.
Click **Install app** to see exactly which requirement is failing.

**“Repair offline cache” then reload**
Fixes a stale or half-registered service worker after editing files.

**My edits don't appear**
The service worker is cache-first. Bump `CACHE` in `sw.js`, or hard-reload, or use
*Repair offline cache*.

**Receipt lines wrap or look misaligned**
Set margins to **None**, scale to **100 %**, disable headers/footers, and match the paper size
in the driver to the app setting (58 mm ↔ 32 columns, 80 mm ↔ 48 columns).

**Logo does not print**
Logos are rasterised to grayscale for thermal output; use a high-contrast image under 300 KB.

**Where is my data?**
In this browser profile, for this origin. Moving from `file://` to `localhost`, changing port,
or switching browser creates a different store — export a JSON backup and restore it there.

**Storage shows `localStorage`**
IndexedDB was unavailable (private mode, restrictions, or an old browser). The app keeps
working; capacity is smaller, so back up more often.

---

## Browser support

| Browser | App | Install |
| --- | --- | --- |
| Chrome / Edge (desktop) | ✅ | ✅ install prompt |
| Chrome (Android) | ✅ | ✅ Add to Home screen |
| Safari (iOS / iPadOS) | ✅ | ✅ Share → Add to Home Screen |
| Safari (macOS) | ✅ | ✅ Add to Dock (recent versions) |
| Firefox | ✅ | ⚠️ no desktop PWA install; app still works offline via cache |

Requires a modern browser with ES modules, `structuredClone` (with a JSON fallback), and
IndexedDB or `localStorage`.

---

## Manual smoke test

Run this against your own deployment to confirm the build behaves as intended:

1. Open the folder over `localhost`, confirm the dashboard shows seeded totals.
2. Install the app; reopen it from the home screen / desktop shortcut.
3. Go offline; reload — the shell loads and the badge reads **Offline**.
4. Register a donor; try a duplicate phone number and confirm the warning + override.
5. Collect five donations mixing cash and cheque, walk-in and registered donors; verify
   receipt numbers increment without duplicates.
6. Print a receipt at 58 mm and at 80 mm; check alignment in the preview and print output.
7. Void a receipt with a reason; confirm totals drop and **Undo** restores it.
8. Open a till with 500, collect 1,000 cash, cash-out 100, close with 1,400 → variance 0.
9. Save a filtered view, reapply it, bulk-select and export the selection as CSV.
10. Backup JSON → wipe all data → restore the file → verify records and counters return.

---

## Limitations

- **Single device, single profile.** There is no sync or multi-user merging; move data with
  JSON backup / restore.
- **Install requires a secure context.** `file://` runs the full app but cannot install a PWA
  or register a service worker.
- **Verification link, not a QR image.** The receipt prints the verification URL as text; no QR
  encoder is bundled, keeping the app dependency-free.
- **Cash and cheque only.** Card / wallet tenders are not modelled.
- **Printing goes through the browser dialog.** Raw ESC/POS over WebUSB / WebSerial is
  intentionally out of scope.
- **Logo is stored as a data URL** inside config, so keep it small.
- **No cashier PIN lock or audit log** beyond void reasons, timestamps and till movements.

---

## License

Use, adapt and deploy freely for your organisation's fundraising. No warranty is provided;
verify totals and keep regular backups before relying on any register in production.
