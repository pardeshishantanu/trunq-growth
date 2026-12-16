# Trunq growth firm

A small firm of AI agents that plans, writes, checks and measures Trunq's content on X and Instagram. A person approves every piece. This is the lean start: 3 teams, 6 agents.

## Structure

```
FIRM.md
shared/
  product.md             what Trunq is; every agent reads it first
  brand-context.md       the idea, words, voice, pillars, logo, colour, type
  brand-kit/             the brand kit v1.0: guidelines, logo, icon, social, tokens, motion, splash
  compliance.md          what may leave the firm
  routing.md             who is called, when, and whom they call
  brief-template.md      the form every handoff uses
teams/
  direction/
    conductor/           orchestrator: routes, plans the week, reviews on Friday
  channels/
    content-lead/        turns one idea into a brief for each channel
    x-creator/           the desk voice on X: playbook.md and seven post types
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

- **SOCIAL_PUBLISHER** in the `agast` repo is the publisher: it holds the linter, the review queue, the dispatcher and the code that builds wire posts and charts. The X creator's playbook is the brief for its desk voice. The two are not connected yet.
- **plexis-growth** holds the older knowledge base and the compliance linter. Its content was written for the Plexis name.
- **commercial-studio** holds the `studio` launcher (items, ending cards, approvals) and the Marketing desk that issues campaign names.

## To start

1. Read `shared/product.md` and `shared/brand-context.md`. Correct what is wrong.
2. Run one week by hand: open each agent folder as a session, give it its job prompt, and pass the ending card to the next agent.
3. Then choose a scheduler.

## Decided on 16 December 2026

| Item | Decision |
|---|---|
| The idea | You keep your money in a trunq, and someone is actively taking care of it |
| The word "agent" | Not used in any public piece. Use "team", "specialists", "keeper" |
| Product language | The wording on trunq.in is final |
| Voice | Calm and plain. Wit in the hook only |
| "AI" | Not in hooks, taglines or bios. Allowed in an education piece as the honest explanation |
| Call to action | None on X. On Instagram, none on market or education pieces and one plain line on a company piece. Jay to confirm |
| Cadence | X: 12 to 15 posts a week, zero to four a day, no fixed slot (the X strategy). Instagram: two carousels and one reel a week |
| X | The X strategy, draft 4, is taught in `teams/channels/x-creator/playbook.md` |
| Funnel | Visit, signup, first action, return. Definitions in the analytics readout template |
| Look | The brand kit in `shared/brand-kit/` |

## Still open

| Item | Whose | Until then |
|---|---|---|
| SEBI registration status today | Owner | All of `shared/compliance.md` applies |
| Price | Jay | No piece states a price |
| Call to action on company posts | Jay to confirm | The working decision above |
| Launcher and scheduler | Jay | The firm is run by hand |
| The eight X decisions in the strategy | Jay | The stricter reading; see the X playbook |

## Where the craft in the roles comes from

Ideas were adapted for Trunq. No text was copied.

| Source | What was taken | Where it is |
|---|---|---|
| Brand-building-skills, `brand-voice` (MIT) | Tone as positions on lines, writing rules, tone by channel, before-and-after pairs, a never-say list | `shared/brand-context.md` |
| Brand-building-skills, `brand-messaging` (MIT) | One core message, three messages each with a proof, a lead message for each reader | `shared/brand-context.md`, `brief-channels` |
| Brand-building-skills, `target-audience` (MIT) | The job people hire the product for, what starts the search, what makes them hesitate, who it is not for, their own words | `shared/product.md`, the readout |
| FutureSearch example pipeline, news content skill | Score candidates before choosing; favour what is surprising and also real news; drop what cannot be sourced; give a person two real options | `weekly-plan`, `line`, `carousel` |
| FutureSearch example pipeline, classifier and proposer | Structured questions and a 1 to 5 score before replying; a reply strategy; the strip test | `reply-brief`, `reply` |
| FutureSearch example pipeline, graphics generator | A title that takes a view; one biggest element; a scored self-check with a limit on attempts | `carousel`, `reel-script` |

Not taken: their sardonic humour (Trunq is calm) and anything that needs a named security or a result.

## Growing it

Add a folder to its team; nothing moves or is renamed. Next teams, in order: `search/`, `brand/`, `studio/`, then `intelligence/`, `lifecycle/`, `b2b/`. See `shared/routing.md`.
