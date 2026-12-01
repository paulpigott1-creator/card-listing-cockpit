# Card-listing cockpit: build your own

A starting brief for building your own app to list sports cards on eBay,
using [Claude Code](https://claude.com/claude-code).

It comes from a working app that one seller uses every day for soccer
cards: photograph a card, and the app works out what it is, finds what it
sells for, writes the listing, sends it to eBay and remembers which box
the card is in. This brief describes that app so Claude can build you a
baseline of the same thing for your sport.

## What is here

| File | What it is |
|---|---|
| [BUILD_YOUR_OWN.md](BUILD_YOUR_OWN.md) | The brief. You give this to Claude Code. |
| [FIELD_NOTES.md](FIELD_NOTES.md) | A tour of the original app's features and the lessons from building it. Read this first if you are deciding whether to try. Claude also reads it as it builds. |
| README.md | This page. |

There is no code here. The brief is a description, and Claude writes the
code for you, shaped by your answers to its questions.

## How to use it

1. Install Claude Code.
2. Download both files: use **Code > Download ZIP** at the top of this
   page, or open each file and press the download button.
3. Make an empty folder and put `BUILD_YOUR_OWN.md` and `FIELD_NOTES.md`
   in it.
4. Open Claude Code in that folder and say:

   ```
   Read BUILD_YOUR_OWN.md and start with the questions.
   ```

5. Answer the questions (your sport, how you store cards, how you take
   photos, and so on) and have five to ten real cards ready. Claude sets
   up your computer and builds the first phase with you.

## What to expect

- **Phase 1 in the first sitting or two.** Photos in, card identified, title written,
  storage location assigned, CSV out. This needs only an Anthropic API key.
- **Pricing and eBay publishing after that**, one phase at a time.
- **A tool you trust after a couple of months.** The pricing rules only get
  good through real use and correcting what it gets wrong.

## What it costs

The app runs on your own computer with your own accounts:

- An Anthropic API key (a few cents a card).
- A paid source of sold prices, once you reach pricing.
- A free eBay developer account, once you reach publishing.
- A few dollars a month of photo storage.

The brief has the details under "What it costs".

## What you need to know going in

- You do not need to be a programmer, but you do need to be comfortable
  installing software and following setup steps for API keys.
- The sport-specific parts (set checklists, title rules, team names) have
  to be built for your sport. The brief tells Claude to ask you about them.
- This is shared as-is, with no support.
