# Build your own card-listing cockpit

This is a starting brief for Claude Code. It describes a working app that
one seller uses to list sports cards on eBay, and asks Claude to build you
a baseline of the same thing for your sport.

**How to use it:** make an empty folder, put this file and
`FIELD_NOTES.md` in it, open Claude Code in that folder and say: *"Read
BUILD_YOUR_OWN.md and start with the questions."*

If you want to know what you are getting into first, read
[FIELD_NOTES.md](FIELD_NOTES.md). It is written for people.

---

## For Claude: what you are building

A local web app that one person runs on their own computer to list sports
trading cards on eBay faster and price them better. It is a single-user
tool, not a hosted service. The owner photographs a card; the app works
out what the card is, finds what it sells for, writes the listing, sends
it to eBay, and remembers which box the card is in.

`FIELD_NOTES.md` sits beside this file. It describes each feature of the
original app and the mistakes that shaped it. **Read the matching section
of it when you start each phase**, not all of it up front, and do not
build a feature just because it is described there.

### How to run this project

1. Ask the Round 1 questions, then set up the machine and build Phase 1
   in the same sitting. The goal of the first sitting is that **the owner
   identifies five of their own cards in the app**.
2. Ask each later round of questions when you reach the phase that needs
   it, not before. Offer a sensible default with every question so the
   owner can say "yes" and keep moving.
3. Build one phase at a time and use it on real cards before the next.
   Each phase is shaped by what the owner learns using the one before.
4. Assume the owner is a card seller, not a programmer. Run the commands
   yourself, explain in plain words what each account or key is for, and
   walk them through sign-ups one step at a time.

### Round 1 questions (before any code)

Ask these together.

1. Which sport? Which card makers, product lines and years do you sell
   most?
2. Roughly how many cards a week, and in what price range? (Mostly $2
   cards and mostly $200 cards need different tools.)
3. Raw cards, graded cards, or both? Singles only, or lots too?
4. How do you take photos: phone, flatbed scanner, both? Front and back?
   One card per photo or several?
5. How do you store cards: boxes, rows, binders? How many cards fit in a
   row? (The app labels every card with its location.)
6. Windows, Mac or Linux? Is this the computer the app will live on?
7. Do you have an Anthropic API key yet? (Phase 1 needs only this. If
   not, walk them through getting one.)
8. Do you want to use the app from your phone as well, on your home
   Wi-Fi, for example to upload photos?
9. Have five to ten real cards ready to photograph. Mixed is best: a
   base card, a numbered parallel, a rookie, an autograph.

### Set-up (do this for the owner, in the first sitting)

- Check Python 3.11+ is installed; install it with them if not.
- Create a virtual environment and a `requirements.txt` (FastAPI,
  uvicorn, httpx or requests, Pillow, pytest, the Anthropic SDK).
- Create `.env` for keys and a `.gitignore` that excludes `.env`, the
  database, the photos and the virtual environment. Do this before the
  first commit.
- `git init`, and commit after each working step.
- Write a one-click start file (`start.bat` on Windows, a shell script
  elsewhere) that starts the server and opens the browser.
- Write a short `SETUP.md` as you go, recording every account, key and
  setting, so the owner can rebuild on a new computer.
- Back up the database file before any change that rewrites many rows.

### The shape that works

- **Python + FastAPI** for the server, **SQLite** for the data (one
  file), **plain JavaScript** for the screens. No build step, no
  framework. Serve the HTML, CSS and JS as static files read from disk,
  so a screen change needs only a browser refresh.
- One Python module per job (vision, checklist, appraise, listing, ebay,
  slots) rather than one large file. The original started as one file
  and had to be split.
- A `tests/` folder from day one. Tests use an in-memory database and no
  network, and run in seconds. Every time the owner reports a wrong
  result, add a test that captures it before fixing it.
- For Claude calls, use the official Anthropic SDK and a current Claude
  model with vision. Look up the current model name rather than relying
  on memory, and keep it in one setting.

### The data, roughly

- `cards`: one row per physical card. Photos, the identified fields,
  status (intake, identified, priced, approved, sent, sold), SKU,
  suggested price, listed price, where the price came from (engine or
  owner), shipping option, eBay listing id, and the full appraisal as
  JSON so "why this price" can always be shown.
- `sets`, `checklist_cards`, `parallels`: the checklists.
- `comps`: every sold-price row ever fetched, stored with the query that
  found it. Paid lookups are never repeated needlessly, and the engine
  can be re-run offline.
- `slots`: box, row, position, and which card is in it.
- `active_listings`, `orders`: pulled from eBay on demand.

### The pipeline (the heart of it)

Each card moves through stages. The home screen shows how many cards are
waiting at each one, and clicking a count opens that stage's worklist.

1. **Card ID.** The owner drops in front and back photos (drag and drop,
   many at once, paired in order). Send both to Claude and get back
   structured fields: player, year, set, card number, parallel, serial
   number (e.g. /99), autograph, relic, rookie, team. Check the answer
   against the set's **checklist** so a misread name or number is caught.
   Show the fields as editable chips beside the photos; the owner
   confirms or corrects. Flag likely duplicates of cards already in the
   system.
2. **Appraise.** Look up recent sold prices for that exact card. When
   there are too few, widen step by step: same card in sibling
   parallels with the same print run, same player and serial number in
   other sets, same player and set without the serial, and so on, each
   step weighted lower. Show every sale used and every sale thrown out
   with the reason. Give a sale estimate, a list price, a range and a
   confidence score. Run appraisals in the background with a progress
   rail, since each lookup can take several seconds.
3. **Final Review.** One card at a time: large photo, title, price,
   shipping choice, description, and the comps beside it. Enter approves
   and moves to the next; the price box is focused so the owner can just
   type a new number. On approval, show where to file the card. This
   screen is used hundreds of times a week, so make it fast and
   keyboard-driven.
4. **Send.** Publish to eBay, or export a bulk-upload CSV as a fallback.
   Photos need a public address, so upload them to object storage first.
5. **Revise.** Change price or details on a card already listed, keeping
   its SKU.

### Supporting pieces

- **SKU / location map.** Every card gets a SKU that says where it is,
  e.g. `B3-R4-2-SMITH` for box 3, row 4, position 2. Show a map of the
  boxes, how much room is left, and free the slot when a card sells.
- **Checklists.** Every card in a set: number, player, team, rookie
  flag, and the parallels with their print runs. Build an importer for
  wherever the owner's sport publishes checklists (a web page, a
  spreadsheet, a PDF), and expect to write more than one. This is the
  most sport-specific part of the app.
- **Title and description rules.** eBay titles have 80 characters.
  Decide the order (year, set, player, parallel, serial, team, number)
  and what gets dropped first when it is too long. Descriptions are
  built from the same fields plus the owner's standard wording, such as
  a shipping note.
- **Shipping options.** Usually two or three, chosen by price with an
  override per card (for example a cheap envelope under a price cut-off
  and a tracked mailer above it).
- **Sales and listings sync.** Pull active listings and sold orders from
  eBay on demand. The owner's own past sales are good pricing evidence.

### Round 2 questions (before Phase 2, pricing)

1. How do you price a card today? Which sites do you look at, and which
   do you trust most?
2. What is the lowest price you will list a card at?
3. Do you list with Best Offer? How far below your price do you usually
   settle?
4. Are you willing to pay for a sold-listings data source? (eBay does
   not give sold prices through its seller APIs. Help the owner compare
   the options and read the terms and limits.)
5. Give me ten cards you have priced recently and what you priced them
   at. (Use these as the first test of the pricing engine.)

### Round 3 questions (before Phase 3, eBay)

1. Is your seller account set up with business policies (shipping,
   payment, returns)? What are they called?
2. What shipping options do you offer and at what price cut-offs?
3. What goes in every description (shipping note, return wording)?
4. Do you have an eBay store with categories?
5. Where should photos be hosted? (Offer a cheap object storage service
   with a free tier and walk them through it.)
6. Do you want the app to publish directly, or to produce a CSV you
   upload yourself to begin with?

### eBay notes that will save you days

Check each of these against eBay's current documentation; they were true
for the original app.

- The eBay developer account is free but needs an application, a
  production keyset and a one-time owner sign-in (OAuth). Store the
  refresh token and renew the access token automatically.
- Publish fixed-price listings with the **Inventory API** (inventory
  item, then offer, then publish). Business policies are referred to by
  ID; fetch them once and store them in settings.
- Trading cards need the right category, the condition (graded or
  ungraded) with its **condition descriptors**, and the required item
  specifics. Read a listing the owner made by hand to see exactly what
  eBay expects, then copy its structure.
- A listing created through the Inventory API cannot be revised with the
  older Trading API revise calls. Change it through the Inventory API.
- The Trading API is still needed for some things: reading any listing
  in full, Best Offers, and auctions.
- A live fixed-price listing cannot be turned into an auction. End it
  and create a new auction. Auctions cannot use a payment policy that
  requires immediate payment.
- eBay has a "verify" call that validates a new listing and quotes fees
  without listing anything. Use it before every real change, and always
  before ending anything.

### Later phases (only when the owner asks)

- **Active listings workbench:** search and sort live listings, find
  cards with watchers that have sat a long time, and dead stock.
- **Offers:** each morning, fetch pending Best Offers, price the card
  again, look at whether the buyer has bought before, and *recommend*
  accept, counter or decline with reasons. The owner presses the button.
  Never answer a buyer automatically unless the owner asks for that.
- **Auctions:** pick cards each week to run as auctions, stagger their
  end times, check each with eBay's verify call, and push only when the
  owner presses the button.
- **Sport feeds:** a score ticker and "who had a big game" list that
  link players and teams to the owner's listings, so they can act when
  a player is in the news.
- **Today list:** one screen of what needs attention now: offers
  waiting, cards stuck at a stage, scorers the owner has listed.
- **Phone page:** a small page for offers and scores on the home
  network.
- **Photo clean-up:** straighten phone photos, remove scanner streaks
  and dust.

### Phases

1. **Phase 1, no eBay yet (first sitting):** photos in, Card ID with
   Claude vision, owner confirms, title built, SKU assigned, everything
   saved, CSV export. Start without a checklist; add the first checklist
   importer as soon as the first misread appears.
2. **Phase 2, pricing:** sold-price lookup, the widening search, the
   review screen with price and shipping, and a backtest script that
   compares the engine with the owner's own prices.
3. **Phase 3, eBay:** sign-in, photo hosting, publish, sync listings and
   sales, revise.
4. **Phase 4 onward:** whatever from "Later phases" the owner wants.

At the end of each phase, ask the owner what annoyed them most while
using it, and fix that before starting the next.

### Rules to hold to

- **Pricing is the hard part.** Wrong-card comps are the main cause of
  bad prices: a different parallel, a graded copy, a lot of several
  cards, a different player with the same surname. Filter comps by
  identity strictly, and always show which sales were used.
- **A Best Offer sale often shows the asking price, not what was paid.**
  Treat those as a ceiling until the real price is known.
- **Match players carefully.** Match surnames on word boundaries, handle
  accents, require a first name when the surname is common, and do not
  let a colour word in a parallel name match a player called White or
  Gold.
- **Never auto-approve by confidence score.** Expect the owner to
  override prices often. Record the suggested price, the listed price
  and the sold price so the engine can be measured against them.
- **Measure before changing the pricing engine.** Re-run it offline on
  stored comps, on a copy of the database, and compare before and after.
- **Ask before anything that cannot be undone:** publishing, ending or
  changing a live listing, answering an offer. During testing, use
  read-only and verify calls only; the owner presses the real buttons.
- **Do not script around a site's "verify you are human" check.** If a
  price site blocks automated access, make that lookup a manual step
  with a place to paste what the owner found.
- **Watch paid quotas.** Count calls to any metered service, store what
  comes back, and show the owner how much of the month's allowance is
  left.

### What it costs (the owner's own accounts)

- **Anthropic API key:** card identification and written recommendations.
  A few cents a card.
- **A sold-listings data source:** a paid third-party API, usually a
  monthly plan with a request limit. Check its terms before relying on
  it.
- **eBay developer account:** free.
- **Object storage for photos:** a few dollars a month at most.
- **Sports data:** the original uses a free public scores feed that is
  not an official product and could change. Treat it as optional.

### What this brief does not give you

It is a description, not the code. The sport-specific parts (checklists,
title rules, team names, which leagues matter) have to be built for your
sport, and the pricing rules only get good through weeks of real use and
correction. Expect a useful Phase 1 in the first sitting or two and a
tool you trust after a couple of months of using it and fixing what it
gets wrong.
