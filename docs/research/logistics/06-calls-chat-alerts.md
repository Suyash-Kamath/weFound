# Calls, chat and alerts

“Masked” means the finder and owner can talk without seeing each other’s phone number.

## 1. Masked calls

```text
Owner taps “Call finder” → our phone provider calls the owner
                         → then calls the finder → joins the two calls
Both people see only the weFound number
```

Each conversation uses **two phone connections**, so most providers charge for both.

| Provider | Price before GST | 3-minute call | Label |
|---|---|---:|---|
| **Plivo** | ₹0.38 a minute per connection; number ₹200 a month | ₹2.28 | Official rates, our calculation |
| **Edesy** | ₹1.50 a minute; number ₹499 a month | ₹4.50 | Official |
| **Exotel** | From ₹9,999 for 5 months, with ₹5,000 of call credit | Rate not published | Official |
| **Twilio** | $0.0496 a minute to an Indian mobile, for one connection | Much higher | Official |

We did not confirm that Plivo allows this use in India. Ask before building.

**Rules for weFound**

- A call works only while a return is open, then the link stops.
- Tell both people before recording. Keep recordings only as long as a dispute needs.
- Each person can block the other with one tap.
- Offer chat first. Many finders will not want a call.

## 2. Masked chat

| Option | How it works | Cost | Verdict |
|---|---|---|---|
| **Our own web chat** | Both people open a private weFound link | No per-message fee | **Use this** |
| **WhatsApp relay** | Messages pass through weFound’s WhatsApp number | ₹0.115 for each message we send, after 1,000 free service messages a month | Later, if people ask for it |
| **SMS relay** | Messages pass through a weFound SMS number | ₹0.16 to ₹0.25 each | No |

The finder should not need an account or an app. The private link is enough.

The system should warn people when a message contains a phone number, UPI ID or request for money.

## 3. Alerts

| Alert | Price before GST | Strength | Weakness |
|---|---|---|---|
| **WhatsApp** | ₹0.115 for a service update | Most people in India read it quickly | Needs approved message templates and consent |
| **SMS** | ₹0.25 at 5,000; ₹0.20 at 16,500; ₹0.16 at 962,500 | Works on every phone | Needs DLT registration |
| **Push** | Free with Firebase | Instant | iPhone users must first add the site to the Home Screen |
| **Email** | Very low; not priced here | Good for receipts | Often seen late |
| **RCS** | ₹0.25 for a service message on Jio | Looks like an app message | New on iPhone; not needed yet |

WhatsApp rates changed on 1 October 2026. Service updates used to be free inside an open 24-hour conversation and are now charged. Marketing messages cost ₹0.8631.

### Recommended order

```text
Tag scanned → WhatsApp + push → not delivered in 2 minutes? → SMS → important and unread? → automatic call
```

### Messages in one return

| Moment | Finder | Owner |
|---|---|---|
| Tag scanned | | Alert |
| Chat reply waiting | Alert | Alert |
| Return booked | Pickup time and code | Receipt |
| Rider close | Alert | |
| Collected | Thank-you | Photo and tracking link |
| Delivered | Reward update | Delivery code and confirmation |

## 4. Rules in India

| Rule | What it means for us |
|---|---|
| **DLT registration** | Required before sending business SMS. Vendor guides report about ₹5,900 with GST |
| **1601 number series** | TRAI is moving service calls in some sectors to these numbers. Courier companies were in the first phase and large online shops in the second. A small company like weFound is probably not covered yet. **Confirm with the phone provider** |
| **Promotional calls** | Keep these separate. Never use a service number for marketing |
| **Data protection rules** | Notified in November 2025. The main duties are expected from about May 2027 |

## 5. What to build first

1. Web chat on a private link.
2. WhatsApp alert with SMS backup.
3. Push for people who install the web app.
4. Masked calls from one provider, switched on only for open returns.
