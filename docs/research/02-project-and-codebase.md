# Project and codebase

## 1. What the PDF contains

`WeFound (1).pdf` has 38 pages: three AI-written briefs for the same product, from Grok (pages 1–6), Claude (6–31) and ChatGPT (31–38).

### Shared core

- Sell designed QR stickers, each with a unique ID and a link whose target can change.
- The owner claims a sticker, links it to an item and chooses what is visible.
- The finder scans and contacts the owner by WhatsApp, email, SMS, call or in-app chat.
- If the owner cannot collect, the item is returned through Shiprocket at the owner's cost.
- The finder can receive a tip, suggested at 5% of the item's value.
- Scans are logged with device, time and location, where the finder consents.
- Organisations can create stickers in bulk from a spreadsheet.
- Admins handle fraud, disputes and exports.

### Conflicts to settle

| Topic | What the briefs say | Recommendation |
|---|---|---|
| Retail price | $5–20 a pack, $5 a sticker, or ₹10–20 each in bulk. The code says ₹50 and ₹249 | Set it from a real print quote and the [market range](09-pricing-and-business-models.md) |
| Fee on tips | 0% or 2–5% | 0% at launch |
| Redirect type | Permanent (301) or temporary (302) | Show the page directly. Browsers can cache a 301, which breaks remapping and scan logs |
| Sticker ID | UUID, sequential, Base62 or `LAFQR-12345` | Random, non-sequential code of 8–10 characters, plus a separate activation code |
| Location shown to owner | Approximate or exact | Approximate by default; exact only when the finder shares it |
| Finder account | Needed for some features, or never | Never needed |
| End-to-end encryption | Promised alongside moderation | Do not promise it. Moderation needs readable messages |

### Leave out of the first version

Blockchain, NFTs, microservices, database sharding, screenshot detection, recycled sticker IDs and ads on scan pages. The market-size figures in the PDF have no sources and should not be used in a pitch.

A stored "tip wallet" could bring the product under the Reserve Bank of India's prepaid-instrument rules. Use a payment provider's payout product and take legal advice first.

## 2. What the code is

| Part | Technology |
|---|---|
| Client | React 18, Vite 5, React Router 6, Zustand, Framer Motion, about 2,100 lines of handwritten CSS |
| Server | Node, Express 4, Mongoose 8, MongoDB, Socket.IO, zod |
| Size | About 4,000 client lines and 1,600 server lines, excluding copied UI components |
| Hosting | Client on Vercel. The server host is not recorded in the repository |

### What works well

- Every owner route checks that the record belongs to the signed-in user.
- Input is validated with zod.
- Sticker credits are deducted atomically and refunded on failure.
- Password reset does not reveal whether an email exists.
- The finder's chat credential is never returned to the owner.

## 3. Feature status against the PDF

| Feature | Status |
|---|---|
| Accounts, items, editing | Built |
| Create a QR code and link it to an item | Built, screen only |
| Relink a sticker to another item | Not offered in the interface |
| Public scan page | Built |
| In-app chat | Built, with a confirmed reconnect bug |
| Hidden phone number | **Not built; the real number is exposed** |
| Owner alerts by SMS, WhatsApp, email or push | Not built |
| Scan log | Partly built; no location |
| Photo upload | Not built |
| Printed stickers, stock, activation | Not built |
| Payments | Not built; credits are free by default |
| Courier returns | Button only, with no action |
| Tips or rewards | Not built |
| Bulk import, teams, admin | Not built |

## 4. Findings

### Critical

| Finding | Where | Effect |
|---|---|---|
| The owner's real number and email are placed in links and in the public response | `client/src/pages/ScanLanding.tsx:108`, `:183`, `:190` | Anyone who scans can keep the number. This breaks the central promise |
| No alert leaves the app | Server has no scan or message notifier | Owner learns nothing unless the chat page is open |
| QR codes use the address of the page that made them | `client/src/pages/Dashboard.tsx:283`, `:341` | A code made on a test address is dead, and printed stickers depend on `vercel.app` |
| Marketing describes missing features | `FeaturesSection.jsx:35`, `TechSection.jsx:13` and `:18`, `Enterprise.tsx:34` | Risk of misleading customers |

### High

| Finding | Where |
|---|---|
| Chat does not rejoin its room after a connection drop, so messages vanish silently. Reproduced with the real chat code and a stubbed database | `client/src/pages/InAppChat.tsx`, `server/src/realtime/chatSocket.js` |
| The finder's only chat credential is written into the page address | `ScanLanding.tsx:121` |
| The item's estimated value is sent to every scanner | `server/src/routes/public.js:25` |
| Sign-in tokens sit in browser storage, last 7 days and survive a password reset | `server/src/middleware/auth.js:7` |
| Plans give credits without payment unless `ALLOW_UNPAID_PURCHASES=false` | `server/src/routes/billing.js` |
| `sticker.userId` is required, so unsold stock cannot exist | `server/src/models/Sticker.js:7` |

### Medium

- "Recovery Rate" always shows 100% (`Dashboard.tsx:106`), and chat always shows "Online" (`InAppChat.tsx:349`).
- "Arrange Delivery" (`ScanLanding.tsx:200`) and the contact form's send button do nothing.
- Owners cannot delete items or deactivate stickers from the interface.
- Scans are recorded by the browser after the page loads, so they can be missed or forged. The owner's own preview counts as a scan.
- The dashboard makes one request per sticker, and no list is paginated.
- `Item.userId` and `Sticker.userId` have no index.
- Rate limits are kept in memory, so they do not work across several servers.

## 5. Checks we ran

| Check | Result |
|---|---|
| Clean install (`npm ci`) | Fails: the lock file does not match `package.json` |
| Client build | Passes: one 585 kB script, 180 kB compressed |
| Lint | Fails: 4 errors, 7 warnings |
| Type check | Fails before checking any code, because of an invalid `ignoreDeprecations` value. With that corrected, 1 error remains |
| Dependency audit, production only | 23 known issues, 4 of them critical |
| Automated tests and CI | None exist |

We did not run the full application against a live database or test the production API.

## 6. Where this leaves the port

Keep the product logic, validation rules, wording, visual identity and the security lessons in the latest commit. Replace the data layer, sign-in, chat transport, page rendering and unused UI scaffolding. If the current site stays public during the rebuild, hide the phone number and remove the unbuilt claims first.
