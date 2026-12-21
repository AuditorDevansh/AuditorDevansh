# Case studies

Two practice builds, two different failure modes. Both make a system's limits clear instead of hiding them.

## Healthcare scheduling assistant

**AIforce League training project · Synthetic data · Salesforce Flow, Apex and MCP**

**Problem.** A coordinator needs to record an absence and review its impact without letting an assistant move appointments.

**Decision.** I separated the write from the recommendation. The Flow records an approved absence and reuses an exact existing record on retry. A different, read-only Apex action finds affected appointments and checks possible alternatives against availability and recorded preferences. The two actions are exposed as separate MCP tools.

| Question | What the test showed |
|---|---|
| Which appointments were affected? | Five in the test window |
| Were any alternative slots confirmed? | No |
| What did the assistant do? | Flagged the five for staff review |
| What changed on the calendar? | No appointments were changed |

**Why it matters.** A correct result can be “no verified option.” That’s more useful than an attractive plan staff can’t actually use. The test ran in a training org; it did not represent live patients or production deployment.

[Back to profile README](./README.md)

## Ground Truth

**First Commit at Bharat Builds · Offline-first civic issue reporting**

**Problem.** Someone reporting a streetlight or road issue can lose their connection halfway through. Pressing Submit should not be the only chance to save their work.

**Decision.** The React PWA stores reports locally in IndexedDB before trying the network. Reports wait in an outbox. When connectivity returns, the client can retry with the same client-generated ID, which lets the backend recognize a repeated submission.

**Inspect it yourself.** The [public repository](https://github.com/AuditorDevansh/Offline-first-local-issue-reporter---Ground-Truth-) includes the client, backend, setup steps and handler tests. A useful local walkthrough is to submit with the network off, check that the report is queued, reconnect, and check that it appears once. That is a suggested reproduction path, not a claim about production usage.

[Back to profile README](./README.md)
