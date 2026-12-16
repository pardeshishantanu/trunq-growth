# Route request

**Needs:** A dated request and its source. The open queue.

**Gives:** For each outcome: the agent that owns it, the next action, the input it needs, a completion check.

## Steps

1. Write the outcome in one sentence. Find the open item that matches it and keep its ID. Open a new item only when none matches.
2. Find the owner in `shared/routing.md`.
3. If the route says parked, do not queue it. Tell the owner which team is missing.
4. If the route says stop, do not queue it. Say which rule in `shared/compliance.md` blocks it.
5. Otherwise write the queue row and hand off with a brief.

If an input is missing, ask for it. Do not guess. End with the ending card.
