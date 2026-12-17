# Long summary

## 1. The requirement

The owner clicks **Book Return** and pays. A partner collects the item from the finder, packs it and delivers it. The finder does not buy packaging, print a label, weigh anything or pay.

This differs from the PDF, where the finder clicks “Arrange Shipment” and fills in the form. The new version is better, because the person who wants the item back does the work.

## 2. Four delivery systems, built for different jobs

| System | Built for | Use for weFound |
|---|---|---|
| **10-minute delivery** | Moving stock from a small local warehouse to a customer | No. It does not collect from strangers |
| **Same-day riders** | One pickup and one drop in a city | Yes, within a city |
| **Courier networks** | Many parcels sharing trucks and planes between hubs | Yes, between cities and states |
| **International express** | Parcels with customs papers | Yes, but expensive and slow to clear |

Pickup-and-drop for the public has been a hard business in India. Dunzo went offline in January 2025, and Swiggy suspended Genie in May 2025. So weFound should not depend on one rider company. [Details](03-how-delivery-works.md)

## 3. Packing is the real problem

- **Borzo:** “No” is its FAQ answer to whether it packs goods. Its terms make the customer responsible for sealed packaging.
- **Uber Parcel:** items must be closed, securely sealed, ready for pickup and no more than 5 kg on a bike.
- **Porter:** its two-wheeler pages do not offer packing. Its packing service is for house moves.
- **Delhivery app:** offers free doorstep pickup and needs no printed label, but does not say that it packs.

Packing at the door does exist. Flipkart’s old-phone buyback includes pickup, packing and shipping. Bombax describes checking, repacking and sealing returns at the door for brands, although its standard terms make the sender responsible for packing. Shadowfax has described photos and packaging for person-to-person marketplaces.

**Our design has three routes:** [details](05-unpacked-pickup.md)

| Route | How it works | When |
|---|---|---|
| **A. Desk** | Institution staff place the item in a weFound sealed bag | Pilot |
| **B. Packing point** | Rider collects the loose item; our packing point packs and ships it | Any distance, once we have a point in the city |
| **C. Pack at the door** | Partner’s pickup person photographs, bags and seals it | When a contract is signed |

## 4. Best partner by distance

- **Same city:** Porter has an API for two-wheelers and works in 50+ cities. Shiprocket Quick connects to several rider companies, which protects us if one closes.
- **Same state and interstate:** Shadowfax first, because it has return pickups, doorstep checks, an API and 16,681 PIN codes. The backup is a packing point with India Post or Delhivery.
- **Abroad:** DHL Express from a packing point. The sender must show ID, so a finder should never be the sender. [Full comparison](04-partner-comparison.md)

## 5. Cost

| Part of one return | Cost with GST where known | Type |
|---|---|---|
| Alerts and one masked call | ₹4 to ₹7 | Our calculation |
| Same-city ride, 10 km | From ₹100 | Official starting rate × distance |
| Same state, 1 kg, backup route | About ₹250 | Our calculation |
| Another state, 1 kg, backup route | About ₹300 | Our calculation |
| DHL to the US, 1 kg | ₹6,984 plus surcharges | Official |

The owner should see one final price and pay before pickup. [Workings](08-costs.md)

## 6. Hiding phone numbers

**Calls:** the finder and owner both connect to a weFound number, and the system joins them. We pay for both sides. Plivo’s published prices come to ₹0.76 a minute. Edesy charges ₹1.50 a minute for a ready-made service.

**Chat:** messages stay on weFound’s own page. WhatsApp only tells the owner that something happened. This is cheaper than relaying the whole chat through WhatsApp, which stopped being free beyond 1,000 service messages a month on 1 October 2026.

**Alerts:** WhatsApp first, SMS if it fails, and push for people who install the app. iPhones allow web push only after the site is added to the Home Screen, so push cannot be the main alert. [Details](06-calls-chat-alerts.md)

## 7. Maps

We need four things: a pickup pin, address search, live tracking and scan history. The courier already supplies live tracking, so we should not build it. Cost is not a concern at our size. Accuracy of Indian addresses is. DIGIPIN, India Post’s free location code, can describe a spot about 4 metres wide and is worth storing with each pickup. [Details](07-maps.md)

## 8. Main risks

| Risk | Answer |
|---|---|
| Item lost, and compensation is tiny | Cap item value at ₹2,000 in the first pilot and ₹10,000 later; photo, seal number and OTP at each handover. See the [proposed policy](12-lost-item-policy.md) |
| Passport, licence, cash or jewellery found | Do not courier. Direct the finder to the police or a safe handover |
| Finder demands money first | Reward is paid only after delivery; add a report button |
| Wrong or fake item | Owner approves the finder’s photo before paying |
| Rider learns private details | Give the partner only what it needs; use masked numbers |
| Partner closes or changes price | Use two partners behind one internal interface |
| Privacy law | Main duties under India’s data protection rules are expected from about May 2027; collect consent from the start |

## 9. Recommendation

1. Start in Mumbai with 2–3 institutions around Andheri and Powai.
2. Give their desks sealed bags and book every ride by hand.
3. Ask Bombax and Shadowfax for a collect-photograph-pack contract.
4. Automate only after ten successful returns.

The earlier [500-tag pilot](../11-gaps-and-opportunities.md) still applies. This research fills in its return step. The [Mumbai pilot plan](11-mumbai-pilot.md) has the details.
