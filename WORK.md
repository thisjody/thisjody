# The work

Writing at [epistemic.sh](https://epistemic.sh). Start with [what it can't do](https://epistemic.sh/repos/what-it-cant-do/), the thread through everything on this page, and [how it's built](https://epistemic.sh/repos/how-its-built/).

Apart from the Capsule, everything here is one person's working system for building, running and measuring AI
systems, built end to end. I compose it from open source and build the seams between the pieces: what an
agent may touch, what it did, and how the checks on it are themselves checked. It keeps growing.

My agents act with real access: they change records and grade each other's work. Most of the repos here start from one
place where something went wrong, show what broke, and build the check that closes it. Several were built or
checked on [lid](https://github.com/thisjody/lid), my build box, described at the bottom of this page.

### Proving what an agent did

- [**Agent Action Capsule**](https://github.com/action-state-group/agent-action-capsule) - an IETF draft
  for recording what an AI agent did so that a stranger can verify it offline. 82 of my pull requests
  merged across six public repos of its organization, 49 of them in capsule-evidence, its producer library.

### Limiting what it may do

- [**least-privilege-agent**](https://github.com/thisjody/least-privilege-agent) - an IAM admin can't
  approve 10,000 suggestions. The agent proposes removing access nobody uses; each kind of removal is
  replayed against a year of history, then goes automatically or to one card for a person. The agent has
  no tool that removes access. · [the story](https://epistemic.sh/repos/least-privilege-agent/)
- [**no-commitments**](https://github.com/thisjody/no-commitments) - a comments-only Linear key was
  refused 17 of 17 direct writes. Then it posted one "@Linear" comment, and within 9 seconds the issue's
  status and owner had changed, recorded as the key owner's change. The repo proves a key against both,
  runs the same test on a local Supabase stack, and ships an agent built to the rule. · [the story](https://epistemic.sh/repos/no-commitments/)
- [**injection-dial**](https://github.com/thisjody/injection-dial) - a planted instruction, turned up one step
  at a time. Shouted, it did nothing; framed as house policy, it got an undefended copy of no-commitments'
  agent to write it, on claude-haiku-4-5. Behind no-commitments' claims check the agent posted no false line,
  and paid in lost updates. AttriGuard's code, a published defence run under this repo's setup, stopped the
  planted status change in 22 of 24 runs but let through the comments the plant caused. · [the story](https://epistemic.sh/repos/injection-dial/)

### Proving the grader

- [**judge-kit**](https://github.com/thisjody/judge-kit) - a clean AI review is not a measured result.
  This is the procedure for measuring an LLM judge before trusting it: a blind consensus key, a sealed
  held-out set, capped tuning. In its demo, the judge's two "false alarms" turn out to be the key's own
  blind spot: three graders agreed, and were wrong. · [the story](https://epistemic.sh/repos/judge-kit/)
- [**tolerance-map**](https://github.com/thisjody/tolerance-map) - how wrong can an answer be and still
  pass a numerical checker? It plants a sized defect and turns it up until the checker says no. On the
  2026 GPU MODE linear-algebra checkers, the room grows with size: at 1024 x 1024 the Cholesky checker
  accepts noise at about one part in 530. · [the story](https://epistemic.sh/repos/tolerance-map/)
- [**scorer-check**](https://github.com/thisjody/scorer-check) - does an eval's scorer give the right
  score? It runs attempts through the task's own tools with a stand-in model: a reference attempt must
  score high, and empty, "I don't know", wrong and tampering attempts must score low. Three bugs in real
  evals, since fixed upstream, are red at each fix's parent and green at the fix. · [the story](https://epistemic.sh/repos/scorer-check/)

### Measuring a trained model

- [**cull**](https://github.com/thisjody/cull) - which retrieval approach should a review team use,
  measured instead of guessed? On the TREC 2010 Legal Track Enron collection, each approach is scored on
  how much of the relevant mail it finds in the top 3%, with 95% intervals; the scorer is cross-checked
  against NIST's own toolkit. On one request Claude alone found 79.5% where keyword search found 29.2%; across all three
  requests, a hybrid tied Claude alone statistically while Claude read 5% of the collection. A fine-tuned
  cross-encoder never beat the linear model. · [the story](https://epistemic.sh/repos/cull/)

### Turning it on my own work

- [**revenium-tool-events-bridge**](https://github.com/thisjody/revenium-tool-events-bridge) - counts
  each tool call an agent makes, once, for billing in Revenium, from the traces its framework already
  emits. Checking it more deeply after its first review found the paths that would have billed a run
  twice. That became the gate I run before a repo is shown: tests shown to go red, a property test,
  a security scan, a blind review, a live run where there is a live service, and docs checked from a fresh
  clone. Each repo's `VERIFICATION.md` says which of these ran and what was not covered. · [the story](https://epistemic.sh/repos/revenium-tool-events-bridge/)

### Where it all runs

```mermaid
flowchart LR
  bridge[revenium bridge] -- where the gate came from --> lid((lid))
  judge[judge-kit] -- how lid's AI reviewers would be measured --> lid
  tol[tolerance-map] -. built and checked on .-> lid
  lpa[least-privilege-agent] -. checked on .-> lid
```

[**lid**](https://github.com/thisjody/lid) composes Discobox, agentgateway and ToolHive, pinned in one
manifest, and builds only the parts between them. What that buys: AI coding agents run unattended in
throwaway sandboxes that hold no keys. The Claude token is added outside the sandbox, only on requests to
Anthropic, and tools come through one gateway. · [the story](https://epistemic.sh/repos/lid/)
