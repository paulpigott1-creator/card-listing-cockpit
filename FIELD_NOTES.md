# Field notes: what the original app does and what it taught me

I sell soccer cards on eBay. Over a few months I built an app with Claude
to do the slow parts of listing: working out exactly which card I am
holding, finding what it sells for, writing the listing and remembering
which box I put it in. I am not a programmer. I described what I wanted,
used it on real cards, and reported what it got wrong.

These notes are for anyone thinking of building their own. The first half
is a tour of the features. The second half is the lessons, which are
worth more than the features.

Contents:

- [Feature tour](#feature-tour)
- [Lessons](#lessons)
- [How the work actually went](#how-the-work-actually-went)
- [If I started again](#if-i-started-again)

---

## Feature tour

### Home screen

A count of cards waiting at each stage: to identify, to price, to review,
to send. Clicking a count opens that worklist. It answers "what should I
do next" without thinking.

### Card ID

I drop in front and back photos, many at a time. Claude reads both sides
and fills in player, year, set, card number, parallel, serial number,
autograph, relic and rookie. The app then checks that against the
checklist for the set. If Claude read card number 47 as a different
player than the checklist says, I see the disagreement and fix it with a
click.

It also warns me when a card looks like one I already have in the
system, with a "not the same card" button for when it is wrong.

### Checklists

A table of every card in a set, with its parallels and their print runs.
This is what turns a good guess into a verified ID, and it is what tells
the pricing step that an orange parallel numbered to 25 is not the same
card as a different parallel also numbered to 25.

Getting checklists in was the most tedious part of the whole project
until we built an importer that reads a published checklist web page in
a few seconds.

### Appraise

For each card the app searches recent sold listings. If it finds enough
sales of that exact card, it prices from those. If not, it widens one
step at a time: sibling parallels with the same print run, the same
player in other sets, and so on, trusting each step less.

Every sale it used is shown, and every sale it threw out is shown with
the reason (graded, a lot, wrong parallel, wrong player). I can see why
the number is what it is, which matters because I disagree with it
often.

There is a separate adjustment for brand-new sets. For the first weeks
after release there are almost no sold comps, so the app learns from how
I have been correcting its prices on that set and scales its suggestions
to match.

### Final Review

One card on screen: big photo, title, price, shipping choice,
description, comps alongside. Enter approves and moves on. If I want a
different price I just type it. When I approve, a banner tells me which
box, row and position to file the card in.

I use this screen more than everything else combined. Making it
one-key was the biggest time saving in the app.

### SKU and box map

Every card's SKU is its location plus the player's surname, something
like `B3-R4-2-SMITH`. When a card sells, the packing slip tells me where
it is. A map shows each box, how much room is left in each row, and
frees the position when a card sells.

### Send and Revise

Approved cards publish to eBay from the app with photos, item specifics,
condition, shipping policy and my standard shipping note. Revise lets me
change a live listing and keeps the SKU.

### Active listings workbench

All my live listings, searchable and sortable: what has watchers but has
not sold, what has sat for months, what a given player's cards are
listed at.

### Offers

Every morning at seven the app fetches the Best Offers waiting on my
listings. For each one it prices the card again, checks whether the
buyer has bought from me before, and writes a recommendation: accept,
counter at a price, or decline, with its reasons. I press the button.
Nothing answers a buyer unless I do.

There is a notes box on each offer. When I look a card up by hand on a
price site, I paste what I found and ask for a re-think, and those
sales are also filed as comps for next time.

### Weekly auctions

Each week the app shortlists cards worth running as auctions, I keep the
ones I want, and it staggers their end times across the evening. It can
time a close for just after a big match involving that player's club.

Pushing an auction ends the buy-it-now listing and creates a seven-day
auction from the same photos and details. Before anything is ended, the
app asks eBay to check the auction and quote the fee. I get a "check
all" button and a "push" button, and push asks me to confirm.

### Score ticker, big games and transfer news

A ticker of today's matches in the leagues I follow, with a small number
beside each club showing how many of its cards I have listed. A list of
who scored a hat trick or a late winner against a top club, linked to my
stock of that player. A transfer news page built from a web search. The
point of all three is to act while a player is in the news.

### Today list and phone page

One screen of what needs me today: offers waiting, cards stuck at a
stage, scorers I have listed. And a small page I can open on my phone
on the home Wi-Fi to answer offers and see scores.

### Photo clean-up

Straightening phone photos, and removing the streaks and dust my scanner
leaves on dark card borders.

---

## Lessons

### 1. The price is the product, and the comps are the price

For a long time the suggested prices were off and I assumed the sold
data was bad. It was not. The app was choosing the wrong sales.

When several parallels share a print run, it treated them as the same
card. Any card of the same player from the same year counted as
"similar". Lots of several cards slipped in as single-card sales. A
player called White matched every "White Sparkle" parallel.

Fixing which sales count did more than any other change. If your prices
look wrong, look at the list of sales used before you blame the data.

### 2. I override the price about half the time, and that is fine

When we measured it, I had typed my own price on about half the cards.
The app's confidence score did not predict which ones: I overrode cards
it was "sure" about nearly as often as the others.

So we dropped the idea of approving high-confidence cards automatically.
The review step is the pricing. The app's job is to put the evidence in
front of me fast, and to keep a record of its price, my price and the
sold price so we can tell whether it is getting better.

### 3. Measure a pricing change before you trust it

Every sold-price lookup is stored. That means the pricing engine can be
re-run on hundreds of past cards, offline, on a copy of the database,
and compared with what I actually priced them at. One round of fixes
came out as 71 cards closer to my price, 45 further away and 302
unchanged. That is a modest gain, and we only know that because we
measured it. Several ideas that sounded good made things worse and
were dropped.

### 4. A Best Offer sale usually shows the asking price

Sold listings that ended by Best Offer often show the list price, not
what the buyer paid. If you treat those as real sales, every price
drifts high. The app treats them as a ceiling unless the data source
can supply the accepted price.

### 5. New sets have no comps

For the first weeks of a new release there are few or no sales, so the
app priced from older sets and was badly low. I was overriding four
cards in five. This is not the engine being wrong so much as there being
nothing to go on. Separate new-set cards from the rest before judging
how good your pricing is.

### 6. Very cheap and very expensive cards fail differently

Under a few dollars the app was nearly always too low, and it kept
suggesting floor prices on cards that deserved better. Above about $30
it was usually too high. Decide your floor early, and look at both ends
separately.

### 7. Checklists are worth the pain

Without a checklist, a vision model will confidently name the wrong
parallel. With one, it is choosing from a short list of what actually
exists. Print runs matter most, because the serial number on the card is
the best clue to which parallel it is.

Our first importer read the manufacturer's PDF and produced parallel
names with pack odds stuck in them and no print runs. The one that
worked reads a published checklist web page. Expect to write a second
importer.

### 8. Some sites do not want robots, and that is their right

The price site I trust most shows a "verify you are human" check. Claude
would not click through it or script around it, and after talking it
through I agreed. That lookup is a manual step: a button copies the
search and opens the site, and I paste back what I find. It takes
fifteen seconds and the pasted sales improve the app's own data.

### 9. Recommend first, automate later

Accepting an offer is a binding sale. Ending a listing loses its
watchers. For anything like that, the app recommends and I press the
button, behind a confirm. Once I have watched the recommendations for
long enough to trust them, we can talk about automating. Not before.

### 10. Ask eBay before you change anything

eBay has a call that validates a new listing and quotes the fees without
creating it. The auction feature uses it before ending the buy-it-now
listing, because the worst outcome is a listing ended and nothing
created in its place. On the first try that check caught a real problem:
auctions cannot use a payment policy that requires immediate payment.
Had we ended first and listed second, the card would have been off eBay
with an error message.

The app also saves the listing's details before ending it, so if the
second step fails it can retry instead of leaving me to rebuild the
listing by hand.

### 11. eBay has two systems and they do not mix

Listings created one way cannot be edited the other way. You cannot turn
a buy-it-now listing into an auction; you end it and make a new one.
Trading cards need condition details in a specific form. None of this is
hard once you know it, but each cost a day to find. The quickest way to
learn what eBay expects is to read back a listing you made by hand and
copy its structure.

### 12. Free data feeds come with quirks

The scores feed is free and unofficial. It took live testing to find
that one date format fails while another works, that league tables do
not arrive in rank order, and that one league comes as two conferences.
The app keeps the last good pull and says which league failed, because
one day the feed will change.

### 13. Small rules add up

- When the year on the card and the season in the set name disagree, the
  set name wins in the title.
- Under my price cut-off a card gets the full shipping note explaining
  the envelope's risks; above it, only tracked shipping is offered and
  the note is shorter.
- A sale I mention only to dismiss ("that one is a random high") must
  not be filed as a comp.
- "Paris" in a title is not always the club you think it is.

Each of these was a wrong result once. Each is now a test.

---

## How the work actually went

- **Use, break, report.** I listed real cards every week. When something
  was wrong I took a screenshot and said what I expected. That loop is
  the whole method.
- **Every fix becomes a test.** There are a few hundred small tests now.
  They do not prove the app is right. They stop an old mistake coming
  back when something nearby changes. I only agreed to them when it was
  put that way, and I am glad I did.
- **One phase at a time.** Offers, auctions and the score ticker all
  came after months of listing with the basic pipeline. I would not have
  known what to ask for earlier.
- **An outside review.** At one point I asked for an impartial review of
  the whole app: screens, speed, accuracy. It produced a long list, and
  we kept that list as a file and worked through it. Keep the list.
  We lost track of it once and I was not happy.
- **Look at the screen, not just the code.** Screen changes were checked
  by driving a browser against a copy of the database and taking
  screenshots, never against my live data.
- **Backups before big changes.** Before re-pricing a couple of hundred
  cards or re-importing a checklist, the database was copied first.

---

## If I started again

1. Start with Card ID and the SKU map only. It is useful on day one and
   needs a single API key.
2. Load a checklist for the set you sell most before you judge the
   identification.
3. Store every sold-price lookup from the first day. You cannot measure
   the engine later without them.
4. Record the suggested price and your own price on every card from the
   first day, for the same reason.
5. Build the one-key review screen early. It pays back every week.
6. Split the code into modules and keep the screens as plain files from
   the start. Ours began as one large file and had to be pulled apart.
7. Use git from the start. We did not, at first.
8. Leave the phone layout, the feeds and the auctions until the pipeline
   is boring.
9. Be patient with pricing. It took months of corrections before I
   trusted it, and I still check.
