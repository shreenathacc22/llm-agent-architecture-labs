# My work in this fork

This is a fork of the Modern AI Pro Solutions Architect lab kit by Balaji Viswanathan. The kit, labs and templates are his; see `README.md` for how to run them. This page lists what I added.

| Path | What I added |
|---|---|
| `artefacts/04-tenancy-and-access.md` | Filled in: identities, permissions, the worst call, tenancy and attribution. |
| `reports/lab2-access-matrix.md` | Lab 2 output: which changes go through for a person, a shared service account and the agent's own identity. |
| `reports/lab3-dry.md` | Lab 3 output: baseline and candidate release against the accuracy and safety gate. |
| `reports/lab4-failure-drills.md` | Lab 4 output: timeout, retry, idempotency and stop-switch drills. |
| `reports/*.jsonl` | The audit trails and traces those runs wrote. |

All runs used `--dry` (canned answers, no network calls, no API key). The other pages in `artefacts/` are still the kit's blank templates.

`reports/` is ignored in the original kit; this fork keeps it on purpose.
