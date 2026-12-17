# Voice note and ready-to-use prompt

Voice note received 17 December 2026. Contents: [English](#1-english-transcript), [Hindi](#2-हिंदी-अनुवाद), [structured brief](#3-structured-brief), [prompt to copy](#4-prompt-to-copy).

**How unclear words were read.** Check these, because the research depends on them.

| Heard | Read as | Why |
|---|---|---|
| "Mass calling", "mass chatting" | **Masked** calling and chat | weFound’s promise is that numbers stay hidden, and you asked for a cost per call |
| "Bordo" | **Borzo** (formerly WeFast) | A same-day courier company in India |
| "DTL, DTP, DTH, DHL" | **DTDC** and **DHL** | The two well-known couriers with similar names |

Side remarks to other people in the room are left out.

## 1. English transcript

Translated from the Hindi and English recording, lightly cleaned.

> We need the main research on courier integration, meaning return logistics. How does logistics actually work today?
>
> Take same-day delivery, such as Porter. How does the logistics behind 10-minute instant delivery work? How do Porter and Borzo work?
>
> Then courier delivery, such as DTDC and DHL. How does it work within a state, to other districts? How does it work between states? How does international logistics work?
>
> Now our requirement. An item has been found somewhere, and the owner books a return. Which logistics can meet our need in each situation: city, state, interstate and another country?
>
> The owner clicks “Book Return” at their end. weFound’s logistics partner goes to the finder and collects the item. In normal logistics the parcel is already packed at the pickup point. Here it is not packed, because we do not want to burden the finder. So our partner must collect the item, pack it themselves and deliver it. How would such a partner work?
>
> Next, how do masked chat and masked calling work? What is the SMS system? How would instant alerts and push notifications work? How expensive will it be: how much per call, and how much per SMS?
>
> Then, how will our map integration work? We need research on all of this.
>
> Put it into a presentation and infographic in the same format: long summary, short summary, and a detailed infographic in a corporate presentation style.

## 2. हिंदी अनुवाद

> हमें कूरियर इंटीग्रेशन, यानी रिटर्न लॉजिस्टिक्स पर मुख्य रिसर्च चाहिए। आज लॉजिस्टिक्स असल में कैसे काम करती है?
>
> उसी दिन की डिलीवरी, जैसे पोर्टर, कैसे काम करती है? 10 मिनट वाली इंस्टेंट डिलीवरी के पीछे की लॉजिस्टिक्स कैसी है? पोर्टर और बोर्ज़ो कैसे काम करते हैं?
>
> फिर कूरियर डिलीवरी, जैसे डीटीडीसी और डीएचएल। राज्य के अंदर, एक ज़िले से दूसरे ज़िले तक यह कैसे चलती है? एक राज्य से दूसरे राज्य में कैसे चलती है? इंटरनेशनल लॉजिस्टिक्स कैसे काम करती है?
>
> अब हमारी ज़रूरत। सामान कहीं मिला है और ओनर रिटर्न बुक करता है। शहर, राज्य, दूसरे राज्य और दूसरे देश, हर स्थिति में कौन सी लॉजिस्टिक्स हमारी ज़रूरत पूरी कर सकती है?
>
> ओनर अपनी तरफ़ से “बुक रिटर्न” दबाएगा। weFound का लॉजिस्टिक्स पार्टनर फाइंडर के पास जाकर सामान लेगा। आम तौर पर पिकअप के समय सामान पैक रहता है। यहाँ पैक नहीं होगा, क्योंकि हम फाइंडर पर बोझ नहीं डालना चाहते। इसलिए पार्टनर सामान ले, खुद पैक करे और पहुँचाए। ऐसा पार्टनर कैसे काम करेगा?
>
> इसके बाद, मास्क्ड चैट और मास्क्ड कॉलिंग कैसे काम करती है? एसएमएस का सिस्टम क्या है? इंस्टेंट अलर्ट और पुश नोटिफिकेशन कैसे काम करेंगे? खर्च कितना आएगा, प्रति कॉल कितना और प्रति एसएमएस कितना?
>
> फिर हमारा मैप इंटीग्रेशन कैसे काम करेगा? इन सब पर रिसर्च चाहिए।
>
> इसे उसी फ़ॉर्मेट में प्रेज़ेंटेशन और इन्फोग्राफिक में डालो: लॉन्ग समरी, शॉर्ट समरी, और कॉर्पोरेट स्टाइल में विस्तृत इन्फोग्राफिक।

## 3. Structured brief

| Topic | Questions |
|---|---|
| **Instant and same-day** | How do 10-minute delivery, Porter and Borzo work? |
| **Courier networks** | How do parcels move between districts, between states and between countries? |
| **Our return** | Which partner suits each distance when the owner books and the finder hands over an unpacked item? |
| **Packing** | Who can collect, pack and deliver, so the finder does nothing extra? |
| **Privacy and alerts** | How do masked calls, masked chat, SMS and push work, and what does each cost? |
| **Maps** | What does weFound need a map for, which provider fits, and what does it cost? |
| **Output** | Short summary, long summary, detailed documents and a corporate infographic presentation |

**A change from the PDF:** there, the finder clicks “Arrange Shipment”. Here, the owner clicks “Book Return”. This research follows the newer instruction.

## 4. Prompt to copy

```text
You are a logistics and product researcher for weFound, an Indian service that
puts QR stickers on belongings. A finder scans the sticker, and the owner gets
the item back without either person seeing the other's phone number or address.

THE FLOW WE WANT
1. A finder scans the sticker, shares a pickup location and keeps the item safe.
2. The owner clicks "Book Return", sees the price and pays.
3. A logistics partner collects the item from the finder.
4. The item is NOT packed. The partner brings packaging and packs it. The finder
   must not buy packaging, print a label, weigh anything or pay anything.
5. The item is delivered to the owner, and the finder can then get a reward.

RESEARCH
A. How delivery works today in India
   - 10-minute delivery (Blinkit, Zepto, Swiggy Instamart)
   - Same-day, point-to-point delivery (Porter, Borzo, Uber, Rapido and others)
   - Courier networks (DTDC, Delhivery, Blue Dart, India Post) within a state
     and between states
   - International couriers (DHL, FedEx, Aramex, India Post), including customs
B. Which of these can serve our flow in four cases: same city, same state,
   another state, another country. For each, give the best partner, a backup,
   price, time, API access, item limits and what can go wrong.
C. Unpacked pickup. Find partners that pack at the doorstep or accept unpacked
   reverse pickups. If none fully fits, design a practical alternative.
D. Masked calling, masked chat, SMS, WhatsApp and push notifications. Explain
   how each works, the Indian rules, and the cost per call, minute and message.
   Work out the cost of one complete return, and of 1,000 returns.
E. Maps. Say what we need (pickup pin, address search, live rider tracking, scan
   history), then compare providers and Indian prices.

RULES
- Use official sites, rate cards, API documents and government rules first.
- Give the date and a link for every price. Say if it excludes GST.
- Label each figure: official, reported by others, our calculation, or unknown.
- Never guess. If a price is only available by quote, say so.
- Consider theft and fraud, fake pickups, batteries, passports and other ID,
  cash, privacy law, and safety when a rider visits a finder's home.
- Do not write or change application code.

DELIVER
1. Short summary (one page)
2. Long summary
3. Detailed Markdown documents with comparison tables and sources
4. A corporate-style infographic presentation
5. One clear recommendation: which partners to start with, what to test first,
   and which decisions the founders must make
```
