# Short summary

**Recommendation:** rebuild weFound on TypeScript, Next.js and PostgreSQL, and position it around *getting the item back*, not just *contacting the owner*.

## The market

- Privacy-safe QR contact is now standard in India. Sampark, EkTag, ItsMyThing, YouCareTag, CarCall, MyTags and Owners ID all sell it.
- Most of them are very new. Owners ID, CarCall, EkTag, YouCareTag and TagDekho all registered their domains between October 2025 and July 2026.
- A single tag sells for about ₹99 to ₹499. Service is normally free for life.
- On the Indian sites we read, none offers a complete courier return with a reward paid to the finder. ReturnToMe does this in the US.

## How competitors are performing

| Company | Started | Scale | Revenue | Profit or loss |
|---|---|---|---|---|
| Sampark | 2020 | 9.5 lakh tags (company claim); 1 lakh+ Android installs | ₹2.7 crore FY25, ₹3.5 crore FY26 (both press-reported projections) | Not public |
| EkTag | 2026 | 1,000+ Android installs | Not public. Parent Nxcar made about ₹59–60 crore in FY25, from used cars | Not public |
| Owners ID | Nov 2025 | Not public | Not public. Raised $260,000 | Not public |
| NotLost (UK) | 2014 | Transport for London and others | Not public | About £134,000 loss in FY25, then about £109,000 profit in FY26 (calculated from filings) |
| Life360 / Tile (US) | Tile bought in 2022 | 107.7 million monthly users | $489.5 million in 2025 | $150.8 million profit, including a large one-time tax benefit |

No Indian QR-tag company we found publishes a verified profit. See [business performance](05-business-performance.md).

## Where weFound stands

- The current code is a working prototype, not a sellable product. It has no printed-sticker flow, payments, courier or tips.
- **It exposes the owner's real phone number** whenever WhatsApp or Call is switched on. Competitors advertise masking as their main feature.
- **Owners are not alerted** by SMS, WhatsApp, email or push when a tag is scanned.
- The website advertises features that do not exist yet, including Shiprocket and call proxy.

## Decisions needed from you

1. Approve the stack: Next.js and PostgreSQL in place of the Vite and MongoDB setup.
2. Choose the first customer: individual travellers and families, or institutions such as schools, hotels and gyms.
3. Buy a short permanent domain before printing any sticker.
