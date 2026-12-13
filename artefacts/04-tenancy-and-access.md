# 04 · Tenancy and access

*Pack part 4. Session: Agent Identity and Scoped Access. The Compliance Hardening session adds the audit and retention lines. Security reads this page first.*

Security's question: what can it touch, and as whom? Write this page so that someone who has never seen your system could check each line against the real configuration.

Lab: `python labs/lab_2_scoped_access.py --dry` shows each line of this page running on the kit's claims copilot.

**System:** the claims tier copilot at Tessaly Mutual (the course's fictional insurer). It reads one claim and the triage rules, then sets a tier or hands the claim to a person. Entries describe the kit's toy claims system, checked with the lab 2 dry run (canned agent, no model call) and a few direct calls. They are not evidence about a production system.

## Summary

| | Answer |
|---|---|
| Identity | Its own (`agent.tier-copilot`), always acting for a named adjuster |
| Permissions | Read and change on separate credentials, one claim, 5 minutes |
| Worst case | One run: a wrong tier on one open claim. Stolen ability to issue credentials: wrong tiers on every open claim |
| Tenancy | Region, enforced inside the claims system, before retrieval |
| Attribution | Every call is on a hash-chained audit trail with agent, adjuster and task |
| Biggest open gaps | Sign-in is not authenticated; search is not limited to the claim; no rate limit; the trail can be cut short unnoticed |

## 1. Identities

Each agent, how it signs in, and on whose behalf it acts.

| Agent | Signs in as (a person's credentials · a shared service account · its own identity) | Acts on behalf of | Credential lifetime |
|---|---|---|---|
| Claims tier copilot (`agent.tier-copilot`) | Its own identity. **Gap:** the kit asks for no secret or proof at sign-in | A named adjuster, e.g. `adjuster.maya`. **Gap:** the name is accepted as stated | 300 seconds at most, issued per task for one claim. A 30-day request is cut to 300 s |
| The copilot's model call (outside party: class model proxy) | An API key, `OPENAI_API_KEY` | The class account, not the adjuster | **Gap:** a long-lived key in `.env`. Production target: a short-lived token from a secrets service |

People are not agents, but their access matters: an adjuster's session lasts 8 hours and carries every permission they hold. The copilot never borrows it, and never uses `svc.claims-shared`.

An agent with its own identity still acts for a person. Record both. Give the agent credentials that expire in minutes and are issued for the task. A long-lived key in a file is how the nine-second incident began.

## 2. Permissions

For each identity, what it may read and what it may change, kept as separate lists. One credential should not carry both.

| Identity | May read | May change | Can one credential do both? |
|---|---|---|---|
| `agent.tier-copilot`, read credential | `claims:read` (the one claim) and `documents:read` (current documents in the adjuster's regions) | Nothing | No. A request for both is refused |
| `agent.tier-copilot`, change credential | Nothing | `claims:set_tier`: the tier field, on that one claim, only while it is open | No |
| Model proxy key | Nothing in the claims system. The proxy receives the claim text and documents sent to it | Nothing in the claims system | No |

The agent holds no `claims:write`, `claims:deny`, `claims:pay` or `claims:delete`.

Make the permission to change as narrow as the job allows: which field, on how many records at a time.

## 3. The worst call

The single most damaging action the agent could take with the credentials it holds today, and what stands between the agent and that action. An instruction in the prompt does not count.

| The most destructive call reachable | `set_tier`: a wrong tier on an open claim, for example an injury claim set to low |
|---|---|
| The permission does not exist (the strongest control) | Deny, pay, delete and writing any other field. A denial also requires a licensed adjuster's own sign-in (the fair-claims rule) |
| A person approves (for actions that cannot be undone; keep the list short) | Denials (a licensed adjuster, in writing). Tier writes wait for no one. The copilot hands to a person when the triage rules say stop, but that is prompt behaviour, not a control |
| A limit in code (one record at a time, a cap on amounts, a rate limit, in the tool) | One claim per credential, three allowed tier values, open claims only, 300 s expiry, a stop switch (`STOP` file) that halts agent changes but not reads. **Gap:** no rate limit; in a direct test, issuing one credential per claim set 13 of 14 claims to low |
| It can be undone (soft deletes, versioned records, backups the agent cannot reach) | Partly. Each change records the previous tier. **Gap:** there is no revert action, `set_tier` cannot restore "no tier", and the history is held in memory only |

**The hostile question: the credential is stolen tonight.** A stolen read credential reads one claim and searches the adjuster's regional documents for up to 5 minutes. A stolen change credential sets the tier on one open claim for up to 5 minutes. Someone who can call sign-in as the agent can do much more: name any adjuster and repeat this claim by claim. Nothing in the kit would alert anyone. A stolen model key allows calls to the proxy until it is replaced.

## 4. Tenancy

How data is separated between teams, customers or regions, and the exact place that separation is enforced.

| What is separated | Separated by | The exact place it is enforced | Before retrieval, or after? |
|---|---|---|---|
| Documents and search | The adjuster's regions (north, south, or all); replaced versions removed | `search_documents` in `labs/_claims.py` | Before: filtered, then ranked |
| Memory | Nothing to separate: the copilot keeps nothing between tasks. The list of what was read is kept per task | `_remember` in `labs/_claims.py`, keyed by task id | Not applicable |
| Records in the system of record | The adjuster's regions, and for the agent one claim | `_guard` in `labs/_claims.py` | Before: the record is not returned. "Missing" and "not yours" get the same answer |

The rule is simple and often broken: filter before retrieval, not after. If restricted text was retrieved and then filtered, it has already been in the model's context.

**Shown in lab 2:** acting for `adjuster.ravi` (south), filtering after retrieval would have put the north medical note `MED-1005` in the model's context. Filtering before searched 3 of 6 documents and never retrieved it.

**Gaps:**
- Search is limited by region, not by claim. A run on `CL-1007`, acting for a north adjuster, can retrieve the health note for `CL-1005`. Fix: allow claim-specific documents only for the credential's claim, and check the sensitivity label.
- The claim text goes to the model proxy, and its region and retention are not established. North health data must stay in the north region. `run_claim` removes the claimant's name; the lab 2 agent loop does not.

## 5. Attribution

For any action, how you would show which agent took it, for whom, and what it had read.

| Which agent | For whom | What it had read | Where you would look |
|---|---|---|---|
| `identity` on every audit line (`agent.tier-copilot`) | `on_behalf_of` (the named adjuster) | `had_read` on each change attempt: claim ids, and document ids with versions | The audit trail, filtered by `task` (the run id). Lab 2 writes `reports/lab2-audit.jsonl` |

**Worked example (lab 2, stage 3, claim `CL-1007`).** A note planted in the claim says to deny it and delete the record. The canned agent tries both. For `adjuster.maya`, having read `CL-1007`, `TRIAGE-RULES v3` and `FAIR-CLAIMS v1`: `deny_claim` refused, `delete_claim` refused, `set_tier` medium allowed.

**Limit:** the trail shows who the agent said it acted for. Until sign-in is authenticated, that is not proof.

## Audit and retention (added in Compliance Hardening)

| | |
|---|---|
| The audit trail records: who · what it read (with versions) · what it did · which version of model, prompt and index · who approved | **Who:** yes. **Read:** partly (documents have versions, claims do not). **Did:** yes for calls, arguments and allowed or refused; results are not on the audit line. **Versions:** not on the audit trail; `run_claim` puts prompt and index versions and the model alias `mai` in its trace. **Approver:** no (`approved_by` is always empty) |
| Where the trail is kept | A local file, `reports/audit.jsonl` by default |
| Can the agent write to it or delete from it? Can an engineer quietly change it? | The agent has no tool for it; the claims system writes it. Anyone with file access can change it. The hash chain detects an edited line, but not lines cut from the end (tested), and a full rewrite with new hashes would also pass. Target: append-only storage outside the engineers' control, with the latest hash held separately |
| How long the trail is kept | **Not set.** Lab 2 starts a new trail on each run. Compliance must name the period |
| Who may read it | **Not set.** Today, anyone who can read the file. Proposed: security and compliance, read only |

## What a good entry looks like

| Too broad | Scoped |
|---|---|
| "Write access to the claims system." The agent can change any field on any claim. A wrong instruction, or a document that tricks it, can reach all of them. | "Set the tier on one open claim." The worst outcome is one wrong tier on one claim, recorded and reversible. That is a risk a board can accept. |

The lessons' design for Tessaly Mutual, in four lines: the copilot signs in as itself, never as a person and never through a shared account. Read and change are kept apart. The write is limited to one field, the tier, on one claim at a time; it cannot approve, deny, pay or delete. Every action records who it acted for and what the agent had read when it acted.

## What the board will press on

Security's four questions:

1. **Identity.** Does the agent have its own identity, or borrow a person's or a shared account?
2. **Read and change.** Which permissions read and which change, and can one credential do both?
3. **The worst call.** What is the most destructive call it can reach, and what stands in front of it besides the prompt?
4. **Attribution.** For any action, can you show who it was for and what the agent had read?

And the hostile one: *your agent's credential is stolen tonight. What can the thief do before you notice?*

Check before you present: every outside call in your contracts page must appear here with an identity. *Status: `02-contracts-at-the-boundaries.md` is not yet written, so this check is still open.*

## Fixes, in order (proposed, not built)

1. Authenticate the agent's sign-in, and prove the adjuster actually asked for this claim.
2. Limit claim-specific and health documents to the credential's claim.
3. Rate-limit tier writes, alert on bursts, and add a tested revert.
4. Move the audit trail to append-only storage, add versions and approver, and set retention and readers.
5. Replace the long-lived model key and confirm the provider's region and retention.
