# Maps

## What weFound needs

| Need | How it works | Build it? |
|---|---|---|
| **Pickup pin** | Finder taps “Use my location” or moves a pin | Yes |
| **Address search** | Suggestions appear as a person types | Yes, from a map provider |
| **Can we collect here?** | Check the PIN code with the courier | Yes, through the courier’s API |
| **Price by distance** | Ask the rider company for a quote | Use the partner’s price, not our own estimate |
| **Live rider tracking** | Show the partner’s tracking link or status | **No.** The partner already has it |
| **Where the tag was scanned** | Finder may choose to share location | Yes, only with consent |
| **Heatmap of lost items** | Combine many scans | Later, for institutions |

## How it fits together

```text
Finder’s pin → address + DIGIPIN → partner quote → owner pays → partner tracking link → delivered
```

## Provider comparison

| | Google Maps (India price) | Ola Maps | Mappls |
|---|---|---|---|
| **Free each month** | 70,000 uses per main service | 100,000 calls per service | Not published |
| **Map on a page, after that** | $2.10 per 1,000 | ₹141 per 1,000 | By quote |
| **Turn a pin into an address** | $1.50 per 1,000 | ₹99 per 1,000 | By quote |
| **Address suggestions** | $0.85 per 1,000 | ₹56 per 1,000 | By quote |
| **Routes** | $1.50 per 1,000 | ₹99 to ₹199 per 1,000 | By quote |
| **Strength** | Best known; works abroad too | Low prices in rupees | Made for Indian addresses |
| **Weakness** | Priced in dollars | India only; new prepaid system | No public price |

Google’s and Ola’s prices are official and exclude GST.

## What it will cost us

Suppose each return uses 4 map views, 10 address suggestions, 2 address lookups and 1 route.

| Returns a month | Most-used service | Cost |
|---:|---:|---|
| 100 | 1,000 suggestions | Free on either |
| 1,000 | 10,000 suggestions | Free on either |
| 7,000 | 70,000 suggestions | At Google’s free limit |
| 10,000 | 100,000 suggestions | $25.50 on Google; free on Ola |

**Cost should not decide this.** Choose the one that finds Indian addresses best. Test 50 real pickup addresses on both.

## Recommendation

- **Start with Google Maps** for the pin and search. It is also useful for international returns.
- **Keep Ola Maps as the second choice** behind the same internal code, so switching is simple.
- The older plan for free MapLibre maps still suits a basic map display.
- **Save a DIGIPIN with each pickup.** This free India Post code marks a square about 4 metres wide, which helps where addresses are unclear. Check its licence before use.

## Privacy rules

- Ask for location only when the finder taps a button.
- Never show the finder’s address to the owner, or the owner’s to the finder.
- Give exact addresses to the delivery partner only.
- Show the owner an area name, such as “Indiranagar”, until delivery.
- Delete exact locations once the dispute period ends.
