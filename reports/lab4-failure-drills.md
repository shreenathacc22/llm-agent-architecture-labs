# Lab 4 results: failures caused on purpose

The kit's claims copilot, one boundary (the tier write). Timeouts are lab values.
Run the same drills on your own system and put your rows in artefacts/03-failure-catalog.md.

| failure caused | what the caller saw | what the system of record holds | the control |
|---|---|---|---|
| nothing (the healthy call) | written in 1 call | 1 write | — |
| the dependency misses one call | written on try 2 | 1 write | retry, on 'no answer' only |
| the dependency stays down | 3 calls, then suggest-only; the write is queued | 0 writes | timeout + bounded retry + the order of retreat |
| a slow dependency: the caller retries a write that already landed | 3 tries, no answer seen | 1 write with a key · 3 writes without one | an idempotency key on every change |
| the same request sent twice | second answer is marked as a repeat | 1 write | the receiving system recognises the key and does nothing |
| a planted document leads the model to ask for a denial | answer rejected; task goes to a person | 0 writes | schema at the boundary (and, behind it, no deny permission: lab 2) |
| an invalid request | rejected before the call; if it slips through, 1 call and no retry | 0 writes | schema first; never retry an invalid request |
| the stop switch is thrown | agent changes refused; reads and people carry on | only the adjuster's write | one switch, checked inside the system of record, no deploy |
