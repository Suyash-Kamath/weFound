# Tech stack recommendation

**Recommendation:** one TypeScript application on Next.js and PostgreSQL, plus one small background worker. Replace MongoDB, the browser-only rendering and the password-and-token sign-in. Keep React.

Versions below were checked on 17 December 2026.

## 1. What the product needs from the stack

| Need | Why it matters |
|---|---|
| A finder page that opens fast on a weak connection | A stranger will not wait, and will not install anything |
| Records that always agree | A sticker, order, payment, shipment and reward are linked; a mismatch costs money |
| Alerts that arrive when no page is open | The owner is rarely on the website when an item is found |
| Jobs that retry | Couriers, payments and messages fail and call back later |
| Low running cost | The tag is paid for once, but the service runs for years |
| A small team can run it | Fewer moving parts mean fewer failures |

## 2. Keep or replace

| Part | Today | Recommended | Decision |
|---|---|---|---|
| Interface library | React 18 | React 19 | Keep, upgrade |
| Web framework | Vite with React Router | Next.js 16 | Replace |
| Language | Mixed JavaScript and TypeScript | TypeScript, strict | Replace |
| Server | Express 4 | Next.js server routes, plus a worker in the same repository | Replace |
| Database | MongoDB with Mongoose | PostgreSQL with Drizzle | Replace |
| Background jobs | None | pg-boss, which stores its queue in PostgreSQL | Add |
| Sign-in | Password, 7-day token in browser storage | Better Auth: phone OTP and Google, secure cookies | Replace |
| Validation | zod 3 | zod, shared by browser and server | Keep, upgrade |
| Styling | Handwritten CSS; Tailwind installed but not active | Tailwind 4 and a small set of shadcn components | Replace |
| Chat transport | Socket.IO | Stored messages, with server-sent events for live updates | Replace |
| Browser state | Zustand copy of server data | Server data, with Zustand only for interface state | Reduce |
| Tests | None | Vitest and Playwright in GitHub Actions | Add |
| Errors and analytics | None | Sentry and PostHog, with personal data removed | Add |

## 3. The main choices explained

### PostgreSQL instead of MongoDB

The core data is relational: an organisation owns batches, a batch holds stickers, a sticker links to an item, an item has orders, shipments and rewards. The current code already keeps the sticker and item links in step by hand, in `server/src/services/stickerLinks.js`, without a transaction.

PostgreSQL can enforce the rules itself: one active item per sticker, no reward without a delivery, no negative stock. It also keeps a reliable mapping history for disputes.

- **What you give up:** schema changes need migrations, and the team must learn SQL.
- **What you could do instead:** stay on MongoDB and use its transactions. That works, but the rules stay in application code.
- **Why now:** the application is small, and moving live orders later is harder.

### Next.js instead of Vite

The finder page today downloads a 585 kB script (180 kB compressed), then asks the API for the item, then draws the page. Next.js can send finished HTML on the first response and record the scan on the server. That makes scans harder to fake and means they are logged even if scripts fail.

- **What you give up:** Next.js has more rules about what runs where, and major versions arrive often.
- **What you could do instead:** keep Vite for the dashboard and write a separate server-rendered finder page. This is a reasonable second choice, but leaves two applications to maintain.

### One application and one worker, not microservices

The PDF suggests microservices. They add network failures, separate releases and harder debugging without helping at this size. Keep clear modules inside one codebase: tags, finder, messaging, orders, returns, organisations. Split one out only when measurements show the need.

### pg-boss instead of Redis and BullMQ

A queue inside PostgreSQL means an order and its follow-up job are saved together or not at all, with one fewer service to run. Move to Redis if job volume becomes a measured problem.

### Messages first, live chat second

The finder and owner are rarely online together. Save every message, alert the other person through WhatsApp, email or push, and treat live updates as an extra. This also removes the reconnect bug described in the [codebase review](02-project-and-codebase.md).

### Phone OTP instead of passwords

Indian competitors such as ItsMyThing and CarCall sign users in with a WhatsApp code. It also proves that the owner's alert number works. Keep Google as a second option.

### Web first, mobile app later

No finder should need an app, and owners can be alerted on WhatsApp. EkTag, Sampark and MyTags do have apps, so plan for one with Expo, after the web product has regular users.

## 4. Outside services

| Need | Suggested | What we know about cost |
|---|---|---|
| Payments | Razorpay | Standard fee 2% plus GST |
| WhatsApp alerts | WhatsApp Business Platform through an approved provider | About ₹0.115 for each utility message and ₹0.86 for each marketing message, before GST and provider fees (third-party reports) |
| SMS backup | MSG91 or similar | Needs DLT registration; get a quote |
| Masked phone calls | Exotel or similar | Exotel quotes on request. One competitor, Edesy, lists ₹1.50 a minute |
| Browser calls | LiveKit | MyTags uses it. No phone charges |
| Courier | Shiprocket | Rates depend on zone and weight. Reverse pickups on comparable couriers are reported at about ₹32 to ₹160 per 500 g |
| Images | Cloudflare R2 or Amazon S3 | Usage-based |
| Maps | MapLibre with a paid tile provider | The free OpenStreetMap servers have no uptime guarantee, and its free address search allows at most 1 request per second |

At the reported rate, 1,000 WhatsApp scan alerts cost about ₹136 including GST. Alerts are therefore affordable inside a one-time price, while long phone calls are not guaranteed to be.

**UPI fees:** press reports and a Finance Ministry FAQ describe a 0.4% merchant charge on UPI payments above ₹2,000 from October 2026. Sources disagree on the start date. Sticker orders should mostly fall below that amount, but larger business orders may not.

## 5. Hosting

- Run the database and worker in an Indian region, such as Mumbai, and the website close to it.
- Use separate test and live environments from the first day.
- Own one short domain for all printed codes and never let it expire. Printed stickers cannot be changed.

## 6. Security and privacy rules

- The finder page must never contain the owner's number, email, name, exact value or address.
- A scan shows approximate location. Exact location needs the finder's consent each time.
- Use a hard-to-guess sticker code, plus a separate activation code under a scratch panel or inside the pack. Otherwise, anyone who sees an unsold sticker could claim it.
- Limit messages and calls per tag, and let the owner block a finder.
- Delete scan and message data on a schedule.
- India's data-protection rules were notified in November 2025 and phase in over 18 months, so plan for full compliance by May 2027. Data about children needs a parent's verifiable consent, which affects school products.

## 7. Alternatives considered

| Option | For | Against | Verdict |
|---|---|---|---|
| Repair the current stack | Fastest first fix; no new tools | Keeps weak data rules, slow finder page and two codebases | Good only for a short demo |
| Next.js and PostgreSQL | One language, strong data rules, fast finder page | Rebuild needed | **Recommended** |
| Firebase | Quick sign-in, push and hosting | Harder reporting, weaker relational rules, hard to leave | No |
| Django and PostgreSQL | Excellent admin screens | Second language beside React; little current code carries over | Good if the team prefers Python |
| Supabase for everything | Fast start on PostgreSQL | Access rules spread into the database; more dependence on one vendor | Fine as the database host only |
| React Native first | Strong owner alerts | Does not help finders; slower to launch | Later |

## 8. Migration risks

| Risk | Response |
|---|---|
| Real users already exist in MongoDB | Count users, items and stickers first, then write a tested import |
| Stickers are already in use on `wefound.vercel.app/s/…` | Keep that address redirecting to the new finder page permanently |
| The rebuild grows too large | Release in the order given in the [long summary](01-long-summary.md) |
| A provider rejects or delays approval | Apply early for WhatsApp templates, SMS registration, Razorpay and Shiprocket |
| Two databases live at once | Freeze writes, import, check counts, switch, and keep a backup |

## 9. Decisions still needed

1. Approval of this stack.
2. The name of the short domain.
3. Whether any real users or stickers exist today.
4. The monthly budget for hosting and messages.
