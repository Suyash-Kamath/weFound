# Technical observations

Everything here comes from page source, response headers, public sitemaps, app-store listings and privacy policies. We did not probe private systems.

## 1. Visible technology

| Company | Website | Hosting or network | Payments | Analytics seen | Owner product |
|---|---|---|---|---|---|
| Sampark | Server-rendered pages | Cloudflare | — | Google, Meta | Web app, Android, iPhone |
| EkTag | Next.js, Tailwind | nginx on Ubuntu | Razorpay | Google, Meta, DoubleClick | Web, Android, iPhone |
| ItsMyThing | Next.js, Tailwind | Cloudflare | — | Google, Meta, Clarity | Web |
| MyTags | Fast static-style pages | Cloudflare; servers in Germany | Razorpay, Dodo, Apple, Google | Google, Clarity, PostHog, Meta | Web, Android, iPhone |
| CarCall | Next.js | Vercel | — | — | Web |
| YouCareTag | Vite and React | Vercel | — | Google, Meta | Web |
| TagDekho | Next.js | Vercel | — | — | Web |
| Owners ID | Shopify | Shopify | Shopify | — | Separate app on return.bio |
| ReturnToMe | Next.js | CloudFront | Stripe, PayPal | — | Web |
| KWICKEY | — | Netlify; data in Frankfurt | Several | — | Web |
| iLost | Next.js, Firebase | — | — | — | Web |
| NotLost | WordPress | WP Engine | — | HubSpot, Hotjar | Separate app |
| Chargerback | Classic ASP | — | — | — | Web |

Next.js is the most common framework among the newer companies, including EkTag, ItsMyThing, CarCall, TagDekho and ReturnToMe. This supports the stack choice but is not the reason for it.

## 2. Product techniques worth noting

### Codes

- Most put a short code in the link. EkTag and ReturnToMe also print a code that can be typed.
- YouCareTag describes an 8-digit tag ID. A purely numeric code gives 100 million combinations, which can be guessed by a program without strict limits.
- weFound's current 8-character code uses 32 characters, giving about 1.1 trillion combinations. Keep that strength.
- Owners ID sells packs with the same code on every sticker. Dynotag supports both identical and unique tags and explains the difference.

### Calls

- Sampark, ItsMyThing, YouCareTag and CarCall describe relayed phone calls.
- MyTags and ItsMyThing offer browser calls. MyTags names LiveKit as its provider, does not record calls, and deletes call records after 90 days.
- Sampark asks the caller for the last four plate digits. This proves that the caller is near the vehicle and is a good, cheap defence against abuse.

### Alerts

MyTags sends to push and email by default, with WhatsApp, Slack and webhooks as options. Webhooks are inexpensive to offer and useful to institutions.

### Returns

- ReturnToMe creates the label, charges the owner and pays the finder after delivery.
- Boomerang and Chargerback connect to USPS, FedEx and UPS.
- The Indian equivalent needs a courier service such as Shiprocket with reverse pickup.

### Matching

Boomerang describes matching on photos, text, dates and place, with a staff member and the guest confirming every match. A first weFound version needs only category, date, place and keywords.

## 3. Privacy practice

| Practice | Who |
|---|---|
| Names every provider and how long data is kept | MyTags |
| Data stored in the EU | KWICKEY, MyTags servers |
| Refers to India's DPDP Act | EkTag, CarCall, MyTags |
| Runs advertising trackers on the demo finder page | EkTag |
| Records page sessions on the demo finder page | MyTags, through Clarity |

**Recommendation:** use no advertising or session-recording tool on weFound's finder page. A finder never agreed to be a customer, and it is an easy way to stand out.

## 4. App-store position

| App | Android installs | Android rating | iPhone rating |
|---|---|---|---|
| Sampark | 1 lakh+ | 3.9 from 1,260 reviews | 3.0 from 126 |
| EkTag | 1,000+ | 4.7 from 27 reviews | 4.9 from 9 |
| MyTags | 100+ | None shown | 5.0 from 3 |

The EkTag and MyTags ratings come from too few people to be meaningful.

## 5. What weFound should take from this

1. Send the finder page as finished HTML.
2. Use long random codes, strict limits and a separate activation code.
3. Print a typed code on every tag.
4. Ask for a small proof of presence before a call, such as the last characters of the code on the tag.
5. Publish a plain table of who sees what and for how long.
6. Put every outside provider behind a small internal interface so that it can be replaced.
