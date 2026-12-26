# Thyra AI

**An AI agent that answers hotel guests, sends prices with photos, bargains within limits and takes bookings.**

> 🚧 **Still in development.** This is a working prototype. No hotel uses it yet. This page shows what it does; the code is private.

[![Get the walkthrough video](media/video.jpg)](https://github.com/Mananranka217/thyra-ai-showcase/raw/main/media/thyra-ai-walkthrough.mp4)

**[Download the 3-minute walkthrough](https://github.com/Mananranka217/thyra-ai-showcase/raw/main/media/thyra-ai-walkthrough.mp4)** (8 MB), with a voice and captions.

The hotel, guests and numbers here are made up, and the AI's replies in the video are scripted. Prices, rooms and bookings come from the working app.

Made by **Manan Ranka** · [LinkedIn](https://www.linkedin.com/in/mananranka/)

## What it does

**For guests**

- **Books in chat**, in English, Hindi or Hinglish
- **Sends photos and videos** of the room with its price
- **Bargains**, but only within the hotel's limit, or asks the manager for a final price
- **Offers nearby dates** when the hotel is full
- **Books a visit** for guests who want to see the hotel first
- **Handles groups** of up to 200 people
- **Helps during the stay**, by sending requests to the right team

**For hotels**

- **One inbox** for every channel, where staff can take over any chat
- **Demand forecasts** for the next 60 nights, with a suggested price for each
- **Discounts for paying upfront**, to reduce cancellations
- **Staff access**, so each person sees only what their job needs
- **Follow-ups, offers, refunds and GST invoices**
- **Hotel numbers:** occupancy, average room price (ADR) and RevPAR, for the whole hotel and for the part Thyra AI booked
- **Lost bookings:** who asked and did not book, why, and what it was worth
- **Targets** for a month, quarter or year, and the commission saved on bookings made in chat
- **All branches on one screen**, with the hotels compared side by side

## How it works

![A guest's message goes to the AI, which asks the booking system for rooms and prices. A price guard checks the reply before it is sent](media/how-it-works.svg)

The AI never makes up a price. Rooms and prices come from the hotel's own rules, and every reply is checked before it goes out.

## Snapshots

**A room with its price and pictures**

![A guest asks for a price and gets it with photos of the room](media/photos.png)

**Booking and paying in chat**

![A guest books in Hinglish and gets a payment card](media/chat.png)

**A visit before deciding**

![A guest books a visit, next to the lead to visit numbers](media/visits.png)

**One inbox**

![Chats from different channels in one list](media/inbox.png)

**Bookings and requests**

![Bookings screen with requests and rooms left](media/bookings.png)

**Hotel numbers**

![Occupancy, average room price, RevPAR and income, with a table by who booked](media/hotel-numbers.png)

**Lost bookings, and why**

![People who asked but did not book, by reason](media/lost-bookings.png)

**Which coming nights are filling**

![The next nights with rooms booked and added in the last week](media/filling-up.png)

**Targets**

![Progress on monthly, quarterly and yearly targets](media/targets.png)

**Demand forecast and suggested prices**

![Forecast chart and suggested prices](media/prices.png)

**Staff access**

![Staff screen with a custom account being added](media/access.png)

**All branches, side by side**

![Overview of bookings and chats, and a comparison of the hotels](media/overview.png)

**Website**

![Home page of the website](media/website.png)

## Where it stands

| Part | Status |
| --- | --- |
| Bookings, prices, bargaining, groups, visits, staff access | Built and tested with made-up data |
| Hotel numbers, lost bookings, targets | Built and tested with made-up data |
| Website chat | Working |
| Demand forecast | Tried on public booking records of two real hotels |
| Payments | Working in test mode |
| WhatsApp, Instagram, Facebook | Built, not connected yet |
| Newer features with the real AI | Not tested yet |

## What's next

1. Test every feature with the real AI
2. Connect a real WhatsApp number
3. Try it with a first hotel
4. Later, other businesses that sell rooms, seats or slots

## Feedback

What would you add? What would stop you from using it? [Open an issue](../../issues), or message me on [LinkedIn](https://www.linkedin.com/in/mananranka/).

Built with React, TypeScript and JavaScript.

© 2026 Manan Ranka. All rights reserved.
