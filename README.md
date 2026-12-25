<p align="center">
  <img src=".github/readme-banner.svg" alt="Gathri banner" width="100%">
</p>

Gathri is a college-only marketplace prototype where students buy and sell what campus life actually cycles through: assignments and files, drawing sheets, drafting tools, lab gear, electronics, books, and hostel essentials.


![Gathri home](screenshot.png)

## What it does

- 17 seeded listings in rupees, in fixed sorted categories, with Special Offers and Most Popular sections.
- Search with a Not Found state, sort, and filters.
- Condition indicators, seller profiles, and reviews, so trust is part of the layout.
- A cart and a 5-step prototype checkout built around meeting on campus and checking the item in person before paying.
- A working sell form, so students can list their own items, and a full profile section.

## Status

Working prototype, built November 2026. No real payment is taken. Built to test whether a campus-only marketplace beats the group chat chaos it replaces.

## Dev log

### 25 December 2026: prototype checkout labelling and safety copy

Audited the 5-step checkout against what it actually does. Already honest: the "PROTOTYPE CHECKOUT · NO REAL PAYMENT" banner, the "Confirm Prototype Order" final button, sample listings and sample reviews labelled as sample, and the done screen stating no payment was taken, no seller was contacted, and the order is saved on the device only.

Three copy gaps fixed locally:

- Step 1 button said "Continue to Payment" but the next step is Pickup / Meetup Point, and steps 2 to 4 said "Apply", which names nothing. Now "Continue to Meetup", then "Continue".
- The payment step had no meetup safety copy. It now reads: "Meet at a public campus point, check the item in person, then pay. Never pay in advance."
- The profile Payment Methods line listed only some methods. It now matches checkout exactly: Campus Wallet, UPI, Google Pay, PhonePe, Cash on Meetup, Card, all prototype.

Privacy and trust check, same day: no analytics, ads or tracking SDK and no network calls found in the app code or dependencies, no Android permissions declared in the app config, and listings, cart, favourites and prototype orders are stored on the device only. Deleting your own listing exists; a full reset-all-data option does not yet and is a follow-up. Refund, cookie, unsubscribe and account-deletion items are not applicable: no real payment, no web tracking, no marketing email and no account.

Local logic tests 11/11 pass and typecheck is clean. These copy fixes are local and not in a phone build yet; phone test pending. No launch or real-payment claim.

## Showcase only

This repository is a showcase. It contains no source code and no build files, and nothing here is open source. The screenshot(s) above are showcase images only. See NOTICE.md.

## Contact

Built by Yash Dashrath, Pune, India.

- Email: yashdashrath18@gmail.com
- LinkedIn: https://www.linkedin.com/in/yash-dashrath
- Yash MediaWorks: https://www.linkedin.com/company/yashmediaworks/
