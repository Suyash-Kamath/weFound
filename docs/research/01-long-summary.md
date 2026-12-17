# Long summary

## 1. What weFound is meant to be

The PDF combines three AI-written briefs for one idea. An owner buys a QR sticker and links it to an item. A finder scans it, contacts the owner without seeing private details, and hands the item back or sends it by courier. The finder can receive a tip.

The three briefs disagree on important points: sticker price, platform fee on tips, the sticker ID format and how precise a scan location should be. They also include ideas that do not help a first version, such as blockchain, NFTs, microservices and database sharding. [Details](02-project-and-codebase.md)

## 2. What exists today

The code is a React and Express application of roughly 5,600 lines, excluding the copied UI components. It covers accounts, items, stickers, scans, plans and live chat, and ownership checks on the server are sound.

It is still a prototype. Four problems matter most:

1. **The privacy promise is not kept.** The scan page puts the owner's real number in a `wa.me` or `tel:` link (`client/src/pages/ScanLanding.tsx:108` and `:183`).
2. **Nobody is alerted.** A scan sends nothing. A chat message only appears if the owner opens the chat page.
3. **Nothing physical can be sold.** There is no stock, activation, print file, order, address or payment. Plan purchases give free credits by default.
4. **The website overclaims.** Shiprocket, call proxy, heatmaps and white-label are advertised but not built.

We also confirmed that live chat silently stops after a connection drop, and that type checking and the clean install both fail.

## 3. The competitive picture

There are four groups.

| Group | Examples | What they sell |
|---|---|---|
| Indian privacy tags | Sampark, EkTag, ItsMyThing, CarCall, YouCareTag, MyTags, Owners ID, TagDekho | Cheap QR tags with hidden numbers |
| Global QR and ID tags | KWICKEY, ReturnToMe, ReturnTag, Dynotag, Okoban, PetHub | Tags plus rewards, shipping, airline links or pet services |
| Trackers | AirTag, JioTag, Tile, Pebblebee | Finding by Bluetooth |
| Lost-property software | Boomerang, NotLost, Chargerback, iLost | Software for venues holding found items |

In India, parking drives the category: Sampark and CarCall are built on it, and EkTag's demo page is a car. It gives buyers a weekly reason to want the tag, while a lost item is rare. The PDF does not mention parking at all.

## 4. How competitors perform

- **Sampark is the clear Indian leader by age and reach.** A review of its Shark Tank India pitch reports ₹3 lakh sales in FY22, and projections of ₹2.7 crore for FY25 and ₹3.5 crore for FY26. It asked for ₹1 crore for 2% and left without a deal. One investor was not convinced that customers need it.
- **Its "9.5 lakh active tags" needs care.** At about ₹275 a tag, that many paid tags would mean roughly ₹26 crore in sales, far above the reported figures. Free printable tags and cheap partner sales may explain part of the gap.
- **EkTag, CarCall, YouCareTag, TagDekho and Owners ID are about a year old or less.** None publishes sales.
- **Earlier companies failed.** StuffBak closed in 2005. FinderCodes is listed as permanently closed, despite reported agreements with Target and Office Depot.
- **Business software can earn money, slowly.** NotLost has accumulated losses of £1.93 million, but its reserves improved by about £109,000 in its latest year.

The lesson is that selling cheap tags with free lifetime service is easy to copy and hard to profit from. [Details](05-business-performance.md)

## 5. Where weFound can win

1. **Complete returns.** Finder scans, owner approves and pays, courier collects, reward is released after delivery. ReturnToMe proves that the flow can be offered, in the US.
2. **Institutions.** Schools, hotels, gyms, events and co-working spaces lose items every week and can buy in bulk. Boomerang and NotLost target larger venues and quote prices through sales.
3. **A faster, local-language finder page.** EkTag offers Hindi. We did not see a wider choice of languages on the finder pages we opened.
4. **Honest proof.** Publish real recovery figures. Most competitors publish only scan or tag counts.

Courier returns are also the riskiest part. Finders need a pickup slot, couriers refuse some items, and fake finds are possible. Test it by hand with a small group before automating it. [Details](11-gaps-and-opportunities.md)

## 6. Recommended stack

| Layer | Now | Recommended |
|---|---|---|
| Web | React 18 with Vite, rendered in the browser | Next.js, with the finder page rendered on the server |
| Server | Express in JavaScript | TypeScript inside the same app, plus one background worker |
| Data | MongoDB | PostgreSQL |
| Sign-in | Password, token in browser storage | Phone OTP and Google, with secure cookies |
| Messages | Live chat only | Stored messages, with alerts on WhatsApp, email and push |

PostgreSQL is the most important change. Stickers, orders, payments, shipments and rewards must agree with each other, and the database should enforce that. Moving now is cheap because the application is small. [Details](03-tech-stack-recommendation.md)

## 7. Suggested order of work

1. Foundation: new app, database, sign-in, tests.
2. Core: sticker batches, activation, finder page, relayed messages and alerts.
3. Selling: shop, payments, orders and printing.
4. Returns: courier pilot, then rewards.
5. Institutions: bulk import, teams, branded pages.

Porting has not started. It needs your approval of the stack and the first customer group.
