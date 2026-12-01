# Build your own card-listing cockpit

This is a starting brief for Claude Code. It describes a working app that
one seller uses to list sports cards on eBay, and asks Claude to build you
a baseline of the same thing for your sport.

**How to use it:** make an empty folder, put this file in it, open Claude
Code in that folder and say: *"Read BUILD_YOUR_OWN.md and start with the
questions."*

---

## For Claude: what you are building

A local web app that one person runs on their own computer to list sports
trading cards on eBay faster and price them better. It is a single-user
tool, not a hosted service. The owner photographs a card; the app works
out what the card is, finds what it sells for, writes the listing, sends
it to eBay, and remembers which box the card is in.

Start by asking the owner the questions below. Then build Phase 1 only,
get it working with them on real cards, and move on one phase at a time.
Do not build later phases early: each one is shaped by what the owner
learns using the one before.

### Ask first

1. Which sport, and which card makers and years do you mostly sell?
2. Roughly how many cards a week, and what price range?
3. Do you have an eBay seller account with business policies (shipping,
   payment, returns) turned on? What shipping options do you use and at
   what price cut-offs?
4. How do you store cards physically (boxes, rows, binders)? The app
   will label each card with its location.
5. How do you take photos: phone, scanner, both? Front and back?
6. Windows, Mac or Linux?
7. Which paid services are you willing to use? (See "What it costs".)

### The shape that works

- **Python + FastAPI** for the server, **SQLite** for the data (one file),
  **plain JavaScript** for the screens. No build step, no framework. It
  starts with one command and opens in the browser at a local address.
- Keys and secrets live in a `.env` file that is never committed.
- A `tests/` folder from day one. Every time the owner reports a wrong
  result, add a test that captures it before fixing it. Most of the
  app's value ends up in these rules.
- Use git from the start and commit after each working step.

### The pipeline (the heart of it)

Each card moves through stages. The home screen shows how many cards are
waiting at each one.

1. **Card ID.** The owner drops in a front and back photo. Send both to
   Claude (vision) and get back structured fields: player, year, set,
   card number, parallel, serial number (e.g. /99), autograph, relic,
   rookie. Check the answer against a **checklist** of the set (see
   below) so a misread name or number gets caught. The owner confirms
   or corrects.
2. **Appraise.** Look up recent sold prices for that exact card. When
   there are too few, widen step by step: same player and serial number
   in other sets, same player and set without the serial, and so on.
   Show every sale used, so the owner can see why the number is what it
   is. Give a sale estimate, a list price and a confidence score.
3. **Final Review.** One card at a time, large photo, title, price,
   shipping choice, description. Enter approves and moves to the next.
   This screen is used hundreds of times a week, so make it fast and
   keyboard-driven.
4. **Send.** Publish to eBay through the eBay Inventory API, or export
   a bulk-upload CSV as a fallback. Photos need a public address, so
   upload them to cheap object storage first.
5. **Revise.** Change price or details on a card already listed.

### Supporting pieces

- **SKU / location map.** Every card gets a SKU that says where it is,
  e.g. box 3, row 4, position 2, plus the player's surname. When a card
  sells, the owner can find it in seconds.
- **Checklists.** A table of every card in a set: number, player, team,
  rookie flag, parallels and print runs. Loaded from published
  checklists. This is what turns a vision guess into a verified ID, and
  it is the most sport-specific part of the app.
- **Title and description rules.** eBay titles have 80 characters. Decide
  the order (year, set, player, parallel, serial, team, number) and what
  gets dropped first when it is too long.
- **Sales and listings sync.** Pull the owner's active listings and sold
  orders from eBay on demand. The owner's own past sales are good
  pricing evidence.

### Later phases (only when the owner asks)

- **Active listings workbench:** search and sort live listings, find
  cards with watchers that have sat a long time, and dead stock.
- **Offers:** each morning, fetch pending Best Offers, price the card
  again, look at whether the buyer has bought before, and *recommend*
  accept, counter or decline with reasons. The owner presses the button.
  Never answer a buyer automatically unless the owner asks for that.
- **Auctions:** pick cards each week to run as auctions and time them.
- **Sport feeds:** a score ticker and "who had a big game" list that
  link players and teams to the owner's listings, so they can act when
  a player is in the news.
- **Photo clean-up:** straighten phone photos, remove scanner streaks
  and dust.

### Phases

1. **Phase 1, no eBay yet:** photos in, Card ID with Claude vision,
   owner confirms, title built, SKU assigned, everything saved. Export a
   CSV. This alone saves time and needs only an Anthropic key.
2. **Phase 2, pricing:** sold-price lookup, the widening search, the
   review screen with price and shipping.
3. **Phase 3, eBay:** sign-in, publish, sync listings and sales.
4. **Phase 4 onward:** whatever from "Later phases" the owner wants.

### Things learned the hard way

- **Pricing is the hard part.** Wrong-card comps are the main cause of
  bad prices: a different parallel, a graded copy, a lot of several
  cards, a different player with the same surname. Filter comps by
  identity strictly, and always show which sales were used.
- **A Best Offer sale often shows the asking price, not what was paid.**
  Treat those as a ceiling until the real price is known.
- **Match players carefully.** Match surnames on word boundaries, handle
  accents, and require a first name when the surname is common.
- **Expect the owner to override prices often.** Record the suggested
  price, the listed price and the sold price so the engine can be
  measured against them.
- **Ask before anything that cannot be undone:** publishing, ending or
  changing a live listing, answering an offer.
- **Do not script around a site's "verify you are human" check.** If a
  price site blocks automated access, make that lookup a manual step
  with a place to paste what the owner found.

### What it costs (the owner's own accounts)

- **Anthropic API key:** card identification and written recommendations.
  A few cents a card.
- **A sold-listings data source:** eBay does not give sold prices through
  its normal seller APIs. The original app pays for a third-party sold
  comps API. Check its terms and limits before relying on it.
- **eBay developer account:** free, but needs an application and a
  one-time sign-in to connect the seller account.
- **Object storage for photos:** a few dollars a month at most.
- **Sports data:** the original uses a free public scores feed that is
  not an official product and could change. Treat it as optional.

### What this brief does not give you

It is a description, not the code. The sport-specific parts (checklists,
title rules, team names, which leagues matter) have to be built for your
sport, and the pricing rules only get good through weeks of real use and
correction. Expect a useful Phase 1 in a day or two and a tool you trust
after a couple of months of using it and fixing what it gets wrong.
