# Your Wedding Planner

*Your AI planner and brain for your wedding.*

An AI wedding planner that actually *remembers* your wedding — your date, your budget, your guest list, the vendors you're talking to — so every time you come back, you're not starting over. You just talk to it. It quietly keeps notes for you behind the scenes.

**You won't be overwhelmed.** There's nothing to fill in, no forms, no setup marathon. You say hi, it asks where you are, and you go from there — whether that's "we just got engaged and have no idea where to start" or "here's a vendor quote, is this a rip-off?" It stays as simple as you need and only grows as your plans do.

Nothing to install, no account. It works with any AI assistant that can read and write files (Claude, Cursor, Gemini, and others), and because it's just plain text, your plan opens in whatever notes app you like — Obsidian, Notion, Apple Notes, or nothing fancy at all.

## What it does for you

Wherever you are, it meets you there and grows with you:

- **Brainstorming** — "should we do local or destination? what's a realistic budget? where do we even start?" It helps you think, and writes down what you decide.
- **Pre-planning** — sets a budget range, a rough guest count, and a timeline that counts backward from your date so nothing sneaks up on you.
- **Planning** — tracks the vendors you're comparing, keeps one to-do list grouped by who to chase, and remembers every open thread.
- **Booking** — the heavy lifting: reads a vendor's quote against their own published prices to catch markups, triages a contract for the clauses that actually bite (cancellation penalties, force-majeure gaps, auto-billed overages), and builds a payment calendar that flags months where everything lands at once.

And whatever stage you're in, it also:

- 📄 **Reads any document** you give it — quotes, contracts, invoices — and explains it, flags overcharges, and pulls out the risky clauses in plain English
- 🔎 **Researches vendors** — finds options in your area or price range, and digs into the ones you're already talking to
- ✅ **Keeps your to-do list and deadline/payment calendar** current, and warns you when payments pile up
- ❓ **Answers "what am I forgetting?"** — checks your plan against a full wedding checklist and tells you what's next for your timeline
- 📋 **Tells you what to ask** before booking any vendor
- 👥 **Tracks RSVPs and helps with seating**
- 🎊 **Handles multi-day and cultural/religious weddings** — several events, each with its own vendors and traditions
- ✈️ **Sorts destination logistics** — room blocks, guest travel info, and currency/fees on payments
- 💌 **Drafts your vendor emails, vows, toasts, and thank-you notes** — in your own voice if you want (paste it one thing you've written and it matches your style; totally optional)

## What you need

An AI agent that can read and write files and hold a conversation — Claude Code / Claude desktop app, Cursor, Gemini CLI, Codex, or anything comparable. That's it.

## Get it onto your computer

Two ways, pick whichever sounds less scary:

**The easy way (no tech needed):**
1. On this page, click the green **Code** button → **Download ZIP**.
2. Unzip it. You now have a `wedding-os` folder — put it wherever you like (your Documents folder is fine).
3. Open that folder in your AI assistant (or in a notes app like Obsidian: *Open folder as vault*), then do the one line below.

**The techie way:**
```
git clone https://github.com/asmr-automations/wedding-os.git
```

## How to start (one line)

Point your AI assistant at this folder and say:

```
Be my wedding planner — read AGENTS.md and let's start.
```

That's it. It'll say hello, ask where you are in planning, and take it from there — a friendly question or two at a time, useful from the first answer. It writes everything down for you; you never have to touch a file yourself unless you want to. (Curious what a finished plan looks like first? Ask it to "show me the example" — a fictional couple, Aisha & Marcus, planned end to end.)

## How it stays yours

- **It's your data on your machine.** Nothing phones home; there's no account, sync, or service.
- **Reshape it by asking.** Want to rename a folder, drop a section, add a vendor category? Tell the agent in plain English — it makes the change and keeps the router consistent so nothing breaks.
- **It moves with you.** Because it's plain Markdown plus a plain-text instruction file, the same folder works in any notes app and with any agent that exists now or in five years.

## Under the hood (you don't need this to use it)

Everything here is for your AI assistant, not for you — but if you're curious what's in the folder:

| File / folder | What it is |
|---|---|
| `AGENTS.md` | The instructions your assistant follows — how to plan with you, and the tricks it uses (reading quotes for fairness, catching risky contract clauses, tracking deadlines). |
| `CLAUDE.md`, `GEMINI.md` | Tiny pointer files so whichever assistant you use finds the instructions. |
| `ONBOARDING.md` | A little notepad the assistant uses to remember where you left off, so you can stop and pick up anytime. |
| `templates/` | The assistant's blank forms — it fills these in from your conversation. You never open them. |
| `reference/` | Built-in know-how the assistant draws on — a full wedding checklist and the questions to ask each vendor. |
| `example/` | A finished pretend wedding (Aisha & Marcus) you can peek at anytime by asking "show me the example." |

## License

MIT — use it, change it, ship your own version.
