# Routing: who is called, when, and whom they call

Six agents. One line of work.

```
owner or schedule
      |
  conductor  ----------------------------->  analytics
      |                                        (Friday readout back to conductor)
  content-lead
    |        |
x-creator  instagram-creator
    |        |
 compliance-reviewer
      |
 review queue (a person approves; the dispatcher publishes)
```

## Fixed rules

1. The conductor calls `content-lead`, `analytics` and `compliance-reviewer`. It does not call a creator.
2. `content-lead` calls the two creators. A creator does not start without its brief.
3. Every piece goes creator → `compliance-reviewer` → the review queue. Nothing skips a step.
4. A job publishes nothing. A person approves.

## Request to owner

| If the request is about | Goes to | Then |
|---|---|---|
| "What do we post this week" | conductor `weekly-plan` | content-lead |
| One post, thread, carousel or reel | content-lead `brief-channels` | the creator, then review |
| "Can we say this" | compliance-reviewer | verdict |
| "Did it work", a number, a tracked link | analytics | conductor |
| A reply to someone on X | content-lead `reply-brief` | x-creator `reply`, then review. A person sends it |
| A wire post on X (the alert, the week) | not this firm | Code in `agast` builds it |
| A desk post on X | content-lead | x-creator, by the playbook in its folder |
| Positioning, a new tagline, the brand kit | the owner | `shared/brand-context.md` is updated by hand for now |
| A website page, SEO, email, a visual asset | conductor | parked: no team yet. Tell the owner what is missing |
| Paid ads, rewards, influencers, PR | conductor | stop: not allowed before registration |
| A product, site or tracking change | conductor | build side, with: Problem, Evidence, Affected surface, Done when |

## What runs without a request

| When (India time) | Chain |
|---|---|
| Monday 09:00 | conductor `weekly-plan` → content-lead `week-calendar` |
| Weekdays 09:30 | content-lead `brief-channels` for the day's slots → creators → compliance-reviewer → review queue |
| Weekdays, once | The owner clears the review queue (about 15 minutes) |
| Friday 17:00 | analytics `weekly-readout` → conductor `weekly-review` → up to three decisions for the owner |

The scheduler is not chosen yet. See `FIRM.md`.

## Teams to add later, in order

1. `search/` when the SEO pages start.
2. `brand/` with a messaging writer, when the positioning is final.
3. `studio/` (editor, visual designer) when editing or images slow the queue.
4. `intelligence/`, `lifecycle/`, `b2b/`.

The full roster of 38 agents is kept as the reference.
