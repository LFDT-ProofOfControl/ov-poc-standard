---
industry: human-resources-technology
use_case: A receiving agent decides whether it may rely on candidate identity checks done by earlier agents in a hiring workflow
submission_type: scenario
claimed_tier: 3
threats:
  - identity-abuse
  - context-blind-authorization
  - insecure-inter-agent-comms
  - audit-tampering
  - trust-opacity
---

# Candidate identity checks handed between hiring agents

> *Illustrative, hypothetical scenario for calibration. Not necessarily
> indicative of any specific organization's current state.*

## Scenario

A sourcing agent finds a candidate. A screening agent reviews the profile
and advances the candidate. A scheduling agent books interviews. Before an
offer, a background-check agent checks identity documents, employment
history and education records. A named person then closes the decision as
accepted or rejected.

Each hand-off carries candidate personal data. The receiving agent has to
decide one question from the record handed to it: may I rely on the identity
check an earlier agent says it did, or do I have to run it again? Today the
stages are usually joined by name and email. A stand-in can sit the
interview and the chain never notices. Documents get collected again at
each stage because the next agent cannot see what was checked, by whom,
under which policy, or whether that authority was still in force when the
check ran.

This differs from `deepfake-interview-insider.md`. That case is about a
fraudulent hire gaining agent authority after onboarding. This case stops
earlier, at the hand-off between hiring agents, and asks what record the
receiver needs before it relies on work it did not do.

## Claimed tier: Tier 3

The receiver decision has to be checkable by someone outside the hiring
platform, from the record alone, without privileged access to the platform
that wrote the record. That is the Tier 3 test. The record must show who
delegated authority to each agent, for what scope, under which policy
version, and when that delegation expired or was revoked. It must bind the
person sourced to the person interviewed and the person background-checked
without collecting identity documents again at each stage.

Three receiver answers are needed, and they are not the same answer:

- Record complete and authority in force at the time of the check: rely on
  it.
- Record proves a violation, for example a revoked credential, an expired
  delegation, or evidence replayed from another candidate: do not rely on
  it.
- A fact the decision depends on cannot be established from the record, for
  example the delegation parent is missing, or revocation status at the
  decision time is unknown: the receiver cannot decide. That is not proof
  the action was unauthorized. It is proof the record is incomplete.

A signed receipt helps here. It verifies signature and linkage. It does
not by itself prove the complete authorization state at a past date. That
needs a ledger with a trusted timestamp, or an equivalent append-only
record with time, so a third party can rebuild which credentials were
valid, which delegations were in force, what had been revoked and when,
and which policy version governed the decision.

## Why not one tier down?

At Tier 2 an auditor with privileged access can check the platform record
after the fact. The receiving agent in the live workflow does not have that
access, and neither does a candidate who later disputes the decision, or a
regulator asking why one candidate was advanced and another was not.
Employment decisions are high risk and they are disputed. If the only way
to check the record is to ask the operator who wrote it, the operator is
marking its own work. Tier 3 is the first tier where the receiver, the
candidate and a third party all read the same record and reach the same
answer.

Tier 4 is not claimed. Nothing here gates execution on cryptographic
proof, and the hiring decision itself stays with a named person.

## Tier by domain

| Domain | Tier | Why |
|---|---|---|
| Provenance | 3 | Each check in the record names the agent, the issuer, the method, the time and the policy version, so a receiver can present it again downstream |
| Privacy | 2 | Candidate documents stay with the checker. The hand-off carries a reference and a result, not copies of identity documents |
| Portability | 3 | The same record has to be readable by the next agent, the hiring company and an outside reviewer without the first platform in the middle |
| Authorization | 3 | Delegation scope, expiry and revocation status at the time of the check must be rebuildable from the record alone |
| Identity | 3 | The person sourced, interviewed and background-checked must be bound as one person across stages |
| Security | 2 | Key handling and platform security matter, but they are not what this use case tests |

## Threats exercised

| Threat | What it looks like here |
|---|---|
| `identity-abuse` | A stand-in sits the interview for the sourced candidate, or a synthetic identity enters the pipeline |
| `context-blind-authorization` | A check that was valid for one role, one country or one policy version is relied on for another |
| `insecure-inter-agent-comms` | A hand-off record is altered or replayed between the screening agent and the background-check agent |
| `audit-tampering` | The platform edits the decision record after a candidate disputes the outcome |
| `trust-opacity` | The receiver is told a check passed, with no issuer, method, time or policy in the record |

## What Proof-of-Control does not verify here

- Whether the identity document itself was genuine. It verifies what check
  was run, by whom, under which policy, and whether that authority held at
  the time.
- Whether the hiring decision was fair or lawful. A complete record of a
  bad decision is still a bad decision.
- Whether the candidate consented to each check. Consent has to be recorded
  and checked under the law that applies to the hire.
- Whether a background-check vendor compiled its source data correctly.

Verification is not validation. Proof-of-Control shows what an agent did
and whether each action stayed within its controls. It does not judge
whether a control was adequate, whether a decision was sound, or whether
an effect settled in the outside world.

## Residual trust assumptions to disclose

- The identity proofing vendor and the credential issuers behind education
  and employment records. Their roots of issuance are trusted, and their
  revocation lists have to be readable at the time of the check and later.
- The clock behind the trusted timestamp, and how often record roots are
  anchored.
- The monitor set for any transparency log, and what happens if monitors
  stop checking.
- How the person is bound across stages. If that binding rests on a device
  or a biometric check, say so, and say what happens when it fails.

## Notes / open questions

- Verification and closure are separate outputs. A record can pass every
  identity check and still be incomplete as a decision because no named
  person closed it. The standard should say whether an unclosed decision
  can carry a conformance claim.
- When revocation status at the decision time cannot be established, the
  honest receiver answer is that it cannot decide. The standard should
  name that answer, so receivers do not report it as a failed check.
- Related open issues from the same author: #192 (conformance criteria
  fixed before assessment), #193 (a named person who answers for a
  disputed claim), #194 (revocation and status mechanism for agent and
  delegation credentials).
