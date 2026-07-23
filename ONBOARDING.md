---
status: template
current_step: welcome
stage: unknown
---

# Where we're at

*(This is a little notepad your planner keeps so it can pick up where you left off. You never need to touch it.)*

Nothing started yet — just say hello and we'll go from there.

## What happens when you start

No forms, no setup marathon. Your planner just:

1. **Says hi** and asks where you are — from "we just got engaged" to "deep in booking vendors."
2. **Gives you something useful right away** — a countdown from your date, a fair-price check on a quote, or a "here's where couples like you usually start."
3. **Keeps notes as you talk.** Your plan builds itself in the background. You'll never be asked to fill in a blank page.

It stays as simple as you need. If you're just dreaming, there's almost nothing to it. As you start booking, it quietly grows to hold the details — budgets, deadlines, vendor contracts — so *you* don't have to keep them all in your head.

---

### For the planner (agent-facing state — keep this current, don't show it to the couple)

`stage` is one of `brainstorming`, `pre-planning`, `planning`, `booking`. Set it from what the couple tells you and match your help + which files you create to it (see the stage table in `AGENTS.md`). Create files only as the conversation produces something worth saving — never scaffold ahead of need.

Progress markers (flip these as they naturally happen in conversation, not as a checklist you march the couple through):

- [ ] `welcome` — said hello, explained in a sentence how this works
- [ ] `stage-known` — learned where they are; set `stage`
- [ ] `first-win` — delivered something useful (timeline, quote check, or a where-to-start)
- [ ] `first-file` — saved the first note (usually `vision.md` or `context.md`)

Once `stage` is set and there's a first file, set `status: living` here — the plan is underway. There's no "done"; it just keeps evolving as they plan.
