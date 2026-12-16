# Trunq growth firm

A small firm of AI agents that plans, writes, checks and measures Trunq's content on X and Instagram. A person approves every piece. This is the lean start: 3 teams, 6 agents.

## Structure

```
FIRM.md
shared/
  product.md             what Trunq is; every agent reads it first
  brand-context.md       positioning, words, voice, pillars, look
  compliance.md          what may leave the firm
  routing.md             who is called, when, and whom they call
  brief-template.md      the form every handoff uses
teams/
  direction/
    conductor/           orchestrator: routes, plans the week, reviews on Friday
  channels/
    content-lead/        turns one idea into a brief for each channel
    x-creator/           posts, threads, reply drafts
    instagram-creator/   carousels, reel scripts, captions
  control/
    compliance-reviewer/ the gate, then the edit
    analytics/           Friday readout, tracked links
```

Each agent folder holds `AGENTS.md` (the role), `prompts/` (one file for each job), `templates/` and `runs/`.

## How a piece moves

1. Monday: the conductor picks the week's ideas.
2. The content lead gives each idea a slot and writes one brief for each channel.
3. Each creator makes its version.
4. The compliance reviewer returns `REVIEW: clear` or `REVIEW: needs changes`.
5. A clear piece goes to the review queue. A person approves it. The existing dispatcher publishes it.
6. Friday: analytics reports. The conductor proposes what to stop and what to do more of.

## What it does on its own, and what it does not

It plans, briefs, writes, checks and measures with no one starting it, once a scheduler is set.
It does not publish, send, spend or contact anyone.

## What exists elsewhere

- **SOCIAL_PUBLISHER** in the `agast` repo drafts the daily market post at 16:00 and holds the review queue and the dispatcher. This firm plans around it.
- **plexis-growth** holds the older knowledge base and the compliance linter. Its content was written for the Plexis name.
- **commercial-studio** holds the `studio` launcher (items, ending cards, approvals) and the Marketing desk that issues campaign names.

## To start

1. Read `shared/product.md` and `shared/brand-context.md`. Correct what is wrong. They were drafted from the live site and the owner's notes.
2. Settle the open items below that block writing.
3. Run one week by hand: open each agent folder as a session, give it its job prompt, and pass the ending card to the next agent.
4. Then choose a scheduler.

## Open items

| Item | Whose | Blocks |
|---|---|---|
| SEBI registration status today | Owner | `shared/compliance.md` |
| May a company post carry a call to action | Jay | company posts at launch |
| "Team of 26 specialists" on the site, or "a trunq and its keeper" | Owner | brand lines |
| May education posts say "AI" | Owner | pillar 2 |
| Voice: calm and plain, or closer to CRED | Owner | every creator |
| Cadence for each channel | Owner | the calendar |
| Funnel step definitions | Owner | the readout |
| Launcher and scheduler | Jay | running without a person |
| Final brand kit | Owner | Instagram visuals |

## Growing it

Add a folder to its team; nothing moves or is renamed. Next teams, in order: `search/`, `brand/`, `studio/`, then `intelligence/`, `lifecycle/`, `b2b/`. See `shared/routing.md`.
