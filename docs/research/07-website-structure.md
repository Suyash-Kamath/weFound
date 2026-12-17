# Website structure and navigation

Menus and page counts come from the live pages and public sitemaps on 17 December 2026.

## 1. Overview

| Site | Pages in sitemap | Main menu | Built to |
|---|---|---|---|
| Sampark | 269 | How it works, Shop, About, Contact, Cart, country | Sell car tags and win search traffic |
| ItsMyThing | 133, of which 112 are products | About, How It Works, Products, Use Cases, Business, Contact, Cart, Login | Sell many designs |
| EkTag | 16 product pages and 33 blog addresses, plus static pages | Products, Use Cases, How it works, Blog, country, Log in | Sell by use case |
| MyTags | Not counted | Use cases, How it works, Digital tags, Shop, Blog, Become a partner, Sign in | Explain and build trust |
| YouCareTag | Single main page | How it works, Features, Buy, Login | Sell from one page |
| CarCall | Not counted | Partnership, About, Resources, Contact, Login, Buy Now | Sell one product |
| Owners ID | Standard Shopify shop | Home, Shop, Contact, Manage QR, Log in, Cart | Sell products |
| TagDekho | 4 | Short, registration-led | Register users |
| Boomerang | 172 | Products, Matching, Impact, Built for you, FAQ, Book a demo, File a claim | Book demos |
| PetHub | 299 | Articles, Store, Pricing, Support, Look up tag | Educate and retain members |

weFound has 20 named pages, including a blog, careers and enterprise page with little real content behind them.

## 2. Site maps

### Sampark

```text
Home
├── How it works
├── Shop: car, bike, door, lost and found, business card, menu QR, accessories
├── Free eTag
├── Auto tools: fuel prices, loan calculator, challan check, games
├── Blog: city pages and partner pages
├── Company: about, Shark Tank, investors, internship
├── Partners: reseller, franchise login
└── App: app.ngf132.com
```

### EkTag

```text
Home
├── Products: single tags, themed packs, institutional packs
├── Use cases
├── How it works and activation instructions
├── Live demo: /DEMO001
├── EkTag compared with AirTag
├── Distributor programme
├── Blog and FAQ
└── Owner login, plus Android and iPhone apps
```

### ItsMyThing

```text
Home
├── Products: filter by size, sort by price, discount and date
├── Bundles
├── Use cases
├── Business
├── How it works, About, Press
├── Affiliate programme
└── Cart, track order, login
```

### MyTags

```text
mytags.io
├── Use cases: keys, luggage, pets, cars, bikes, electronics, kids, medical ID
├── How it works, private tags, calls, Lost Mode
├── Digital tags: first one free
├── Shop: physical tags, India only
├── Business and partners
├── Demo finder page: /t/demo-backpack
└── web.mytags.io: owner app
```

### ReturnToMe

```text
Home
├── Look up a found item by code
├── Audience pages: parents, commuters, travellers, earbuds, organisations
├── Plans
├── Support
└── Login and dashboard
```

## 3. Patterns worth copying

1. **A live demo finder page.** EkTag and MyTags let a buyer see exactly what a finder sees. This is the most convincing proof on either site.
2. **A "found something?" entry.** ReturnToMe, Dynotag, PetHub and Boomerang let a finder type a code. It saves the return when the QR is scratched.
3. **One page per use case.** It helps search and speaks to one buyer at a time.
4. **Separate shop and app addresses.** Marketing can change without touching the owner's dashboard.
5. **A comparison page that admits limits.** EkTag explains that a QR tag is not GPS.

## 4. Patterns to avoid

- Selling unrelated accessories beside the main product, as Sampark does.
- Large numbers of thin, near-identical search pages.
- Prices, delivery times or fees that differ between pages. We saw this on EkTag, ItsMyThing, MyTags and YouCareTag.
- Login or shop as the only route for someone who has just found an item.

## 5. Suggested structure for weFound

```text
wefound (main site)
├── Home
├── How it works
├── See a live demo
├── Shop
├── For institutions
├── Help and FAQ
├── I found something: enter a code
└── Privacy, terms, refunds, shipping

Short domain
└── /{code}: finder page, with no menu or advertising

App
├── My items
├── Found items and returns
├── Messages
├── Orders
├── Alerts and privacy
└── Organisation: batches, staff, reports
```
