# UI/UX and user journeys

## 1. Finder pages we opened

Both pages were opened at 375 × 812, the size of a typical phone.

| | EkTag demo | MyTags demo | weFound today |
|---|---|---|---|
| First thing shown | Website header, demo banner, shield icon and large title | Item name and owner's note | Item card |
| Actions | Message, email, emergency, four quick alerts, report | Call owner, message owner | WhatsApp, call, email, chat, inactive delivery button |
| Action visible without scrolling | No; below the fold | **Yes; fixed near the bottom** | Depends on the description length |
| Privacy message | Both people stay anonymous | Beside the call button | None beside the buttons |
| Language switch | Hindi | None seen | None |
| Message form | Optional name and up to 500 characters | Reason first, then details, in two steps | Full chat page |
| Distractions | Cart, menu, WhatsApp support button and an advert | One small link | Small "Powered by" line |
| Trackers seen | Google, Meta and DoubleClick | Microsoft Clarity and Cloudflare | None found in the code |

**MyTags has the better layout.** It puts the item first, offers two clear actions and explains privacy at the moment of choice. EkTag is better on quick alerts and language.

The demo banner adds height to EkTag's page, so a real tag may show its actions slightly higher.

## 2. Journeys compared

### A finder returns an item

| Step | EkTag | MyTags | ReturnToMe | weFound today |
|---|---|---|---|---|
| 1 | Scan | Scan | Scan or type the code | Scan |
| 2 | See item and owner message | See item and note | See item and reward | See item |
| 3 | Pick alert, message or call | Pick a reason | Fill in a return form | Pick a contact method |
| 4 | Send | Add details and send | Get a free label | **See the owner's number** |
| 5 | Arrange a meeting | Arrange a meeting | Drop the parcel off | Arrange it yourselves |
| 6 | — | — | Receive the reward after delivery | — |

### An owner starts using a tag

| Step | Typical Indian competitor | weFound today |
|---|---|---|
| 1 | Buy online, often with cash on delivery | Create an account |
| 2 | Receive the tag in 3–7 days | "Buy" a plan, without paying |
| 3 | Scan the tag to activate | Create an item |
| 4 | Verify a phone number with a code | Generate a QR on screen |
| 5 | Name the item and choose what finders see | Take a screenshot and print it somehow |
| 6 | Test the tag and receive an alert | No alert arrives |

### A venue handles lost property

1. Staff photograph and log a found item.
2. A visitor reports a loss through a link or QR code.
3. The software suggests matches and staff confirm.
4. The visitor proves ownership.
5. The visitor collects the item or pays for postage.

Boomerang, NotLost, Chargerback and iLost all follow this pattern. It begins with the *found* item, while a tag begins with the *owner*. A product for institutions needs both.

## 3. Observations by theme

### Trust

- The strongest sites explain exactly who sees what. MyTags uses a table for it.
- Unsupported claims weaken trust, such as guaranteed recovery times or "only 5 left" on most products.
- A finder also worries: "Will they accuse me?" or "Will I be charged?" ReturnToMe answers this directly by saying the finder pays nothing.

### Activation

- The best flow is: scan the new tag, verify the phone, name the item, done.
- MyTags recently added short claim codes, so users no longer need to copy a link. weFound should start with these.

### Alerts

- WhatsApp is the expected channel in India.
- An alert should name the item, say where it was scanned and offer one clear next step.

### Accessibility

- Large buttons, strong contrast and plain words matter because finders may be older or in a hurry.
- EkTag's first view uses very large headings but pushes the actions down.
- Print a short code and address under every QR.

## 4. Recommended weFound journeys

### Finder

```text
Scan → item, photo and "You found Asha's bag"
     → choose: "I have it" · "I can see it" · "Something else"
     → share location (optional)
     → leave a message, with or without contact details
     → choose: meet · hand to a desk · courier pickup
     → a private link to follow the reply
```

Use only a first name or nickname, and only if the owner allows it. The private link fixes today's problem, where a finder who closes the page never sees the answer.

### Owner

```text
Alert → see message, place and photo
      → reply or call through weFound
      → choose meeting, desk or courier
      → approve courier cost and reward
      → confirm the item arrived
      → reward released → item marked "Home"
```

### Design rules for the finder page

1. Show the item and the main action on the first screen.
2. Offer no more than three choices at once.
3. Show no cart, advert or sign-up request before the message is sent.
4. Keep the page light and usable before scripts load.
5. State the privacy promise next to the button.
6. Offer Hindi and English at launch, then add languages based on use.
7. Give a useful page for lost, inactive and unclaimed tags, never a plain "not found".
