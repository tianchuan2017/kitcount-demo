# KitCount

[View the six-slide proposal (PDF)](KitCount.pdf) · [Nomad Tech](https://nomadtech.work.gd/)

A buying assistant can quote the right price for a microphone and still get the order wrong. Try these three listings. A school can spend $510 including shipping. It needs 24 microphones and 48 foam covers. Spare units are fine. An extra pack of six matching covers costs $21.

| Listing | Offer | What would you buy? |
| --- | --- | --- |
| A | $18 for one microphone with one cover | [Reveal A](#offer-a) |
| B | $42 for two microphones with four covers | [Reveal B](#offer-b) |
| C | $17.50 for a microphone with “accessories included” | [Reveal C](#offer-c) |

## Offer A

24 boxes cost $432. The missing 24 covers add four packs at $21. The full order would cost **$516**, or $6 over budget.

## Offer B

12 boxes supply all 24 microphones and 48 covers for **$504**. The buyer can place this on the shortlist with $6 to spare.

## Offer C

The boxes cost $420. The seller needs to tell us how many foam covers come with each microphone.

* If the seller confirms **zero covers**, eight packs bring the total to **$588**.
* If it confirms **one cover**, four packs bring the total to **$504**.
* With **two covers**, the total stays at **$420**.

The same missing fact can change a rejection into a tie or the best offer. Ask the seller before ranking C.

## Local experiment

The test set contains 972 synthetic orders at a fixed $510 cap. It varies the required microphones (18, 24 or 25), microphones per box (1, 2 or 3), covers per microphone (0, 1, 2 or unspecified), price per microphone ($17, $18 or $21), extra pack size (4, 6 or 8) and pack price ($19.50, $21 or $23.50). Each microphone needs two covers. Each order uses a single seller. The quoted prices include delivery and all charges.

The solver compares whole boxes and packs. The reference calculation separately enumerates possible purchases. Both return 391 orders within budget, 365 over budget and 216 requiring a seller answer. If the boxes alone exceed the cap, the order is over budget even when the cover count is missing. Buying the fewest microphone boxes first gave the wrong minimum cost in 21 cases.

The local prototype uses structured inputs. Bilingual extraction and testing on UOMI are proposed work. These examples use invented listings. No customer purchase, vendor participation or award is involved.

Chuan Tian · Nomad Tech · 1 January 2027
