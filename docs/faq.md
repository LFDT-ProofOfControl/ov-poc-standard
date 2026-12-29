# Frequently Asked Questions (informative)

***This section answers:*** *The questions asked most often by security practitioners, frontier labs, regulators, insurers, and the people deciding whether to adopt or contribute.*

This document is informative. It adds no requirements. Every answer points to the normative text it derives from, and where the two ever differ, the normative text wins.

---

## Contents

1. [What problem is Proof-of-Control solving?](#1--what-problem-is-proof-of-control-solving)
2. [What exactly is verified, and what is not?](#2--what-exactly-is-verified-and-what-is-not)
3. [Where does it attach in my stack?](#3--where-does-it-attach-in-my-stack)
4. [How does it fit with the standards I already use?](#4--how-does-it-fit-with-the-standards-i-already-use)
5. [We already have guardrails and an agent harness. Why do we need Proof-of-Control?](#5--we-already-have-guardrails-and-an-agent-harness-why-do-we-need-proof-of-control)
6. [How is this different from ZKML, TEEs, formal verification, or interpretability?](#6--how-is-this-different-from-zkml-tees-formal-verification-or-interpretability)
7. [Is Proof-of-Control necessary if I run open-source, open-weights, or local AI?](#7--is-proof-of-control-necessary-if-i-run-open-source-open-weights-or-local-ai)
8. [What does a verifier actually learn about my system?](#8--what-does-a-verifier-actually-learn-about-my-system)
9. [When do I need Proof-of-Control?](#9--when-do-i-need-proof-of-control)
10. [Has anyone actually built this?](#10--has-anyone-actually-built-this)
11. [Whose technology is it built on?](#11--whose-technology-is-it-built-on)
12. [Is the evidence post-quantum safe?](#12--is-the-evidence-post-quantum-safe)
13. [When will someone require this of me?](#13--when-will-someone-require-this-of-me)
14. [Does this change our liability exposure?](#14--does-this-change-our-liability-exposure)
15. [Is this a real certification, or a badge?](#15--is-this-a-real-certification-or-a-badge)
16. [Where is the standard right now?](#16--where-is-the-standard-right-now)
17. [Who owns it, and under what license?](#17--who-owns-it-and-under-what-license)
18. [How do I get involved?](#18--how-do-i-get-involved)

---

## 1 · What problem is Proof-of-Control solving?

Proof-of-Control addresses the **Verifiability Gap**: the widening distance between what AI agents do and anyone’s ability to openly verify that they stayed within the controls they were given. Agents act across boundaries you cannot see beyond, and the only account of what they did comes from the system being asked about.

Some of it cannot be prevented at the interface. The NSA’s May 2026 [guidance on the Model Context Protocol](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf) says: “These should not be viewed as isolated problems that can be patched at the interface or endpoint level.” Where a class of risk cannot be prevented, the record of what happened is the remaining control.

<!-- site-figure: gap-chart -->

| If you are | What you cannot do today |
|---|---|
| A CISO or security leader | Show your board what your agents did last quarter |
| A frontier lab | Show what happened in deployments you do not run, on an interface you published |
| A regulator | Confirm that a high-risk system operated within authorized parameters |
| An insurer | Underwrite what you cannot audit |
| In procurement | Compare two vendors on the one question that matters: can you show me what your system did, and can I verify it without trusting you |
| A person using an agent | See what it did with your data, your authorization, and your decisions |

**More:** [Why verification matters](why-verification-matters.md)

---

## 2 · What exactly is verified, and what is not?

Proof-of-Control verifies that an agent stayed inside the boundaries that were set. It covers evidence emitted at the moment of execution, for **control-governed actions**, across six domains: provenance, privacy, portability, authorization, identity, and security. Conforming evidence satisfies four criteria:

* **Binary:** The action stayed within bounds, or it did not.
* **Contemporaneous:** Generated at the moment of execution, never reconstructed afterward.
* **Tamper-evident:** The record cannot be altered without the alteration showing.
* **Transparent:** Explicit about its residual trust assumptions.

**What it covers is what you declared.** The evidence covers the control-governed actions in your declared scope, not every action an agent took (see question 9).

| Proof-of-Control shows | Proof-of-Control does not judge |
|---|---|
| Whose agent it is, and who answers for it | Whether the controls it ran under were adequate |
| What it was authorized to do | Whether granting it that authority was wise |
| Whether each control-governed action stayed in bounds | Whether the model itself is safe or deterministic |
| Evidence anyone can openly verify, produced as it runs | Whether an action’s effects settled in the outside world |

Verification is not validation.

**More:** [C1 to C6 for the domains](../0.1/en/0x10-C01-Provenance.md) · [C7 for the evidence properties](../0.1/en/0x10-C07-Evidence-Generation-and-Properties.md)

---

## 3 · Where does it attach in my stack?

Proof-of-Control attaches at the action boundary, where policy controls are evaluated and tool calls execute. Every tool call and side-effect invocation must route through an **Action Interception Gateway** running as a separate process from the agent, with no bypass path: no network or credential route to its tools that goes around it (C7.1.1, Level 3). The gateway blocks out-of-scope actions rather than flagging them, and records the rejection (C4.1.3).

An assessor tests this requirement rather than assuming it holds. The no-bypass condition is the hardest part to meet, and the gateway’s own integrity is in scope too (C6).

How a broad mandate became a specific policy is your work, and Proof-of-Control never judges whether the control you chose was the right one.

Proof-of-Control attaches here. Every control-governed action either stayed inside its control or did not, and the gateway records that binary fact.

Proof-of-Control produces the same evidence from a sealed proprietary model behind an API as from a published model on your own hardware, and nothing in the stack has to be exposed.

Proof-of-Control turns the controls you already assert to counterparties from assertions into evidence, one at a time, in whatever order your risk says.

**More:** [Where Proof-of-Control attaches](../0.1/en/0x03-Using-Proof-of-Control.md) · [The gateway requirement, C7](../0.1/en/0x10-C07-Evidence-Generation-and-Properties.md) · [C9, the System surface](../0.1/en/0x10-C09-System-Surface-MAESTRO.md) · [Appendix B, the per-layer mechanism inventory](../0.1/en/0x91-Appendix-B_Proof-Mechanism-Inventory.md)

---

## 4 · How does it fit with the standards I already use?

Proof-of-Control complements the standards you already run by supplying the evidence they depend on. Threat models (MITRE ATLAS) define failure modes. Control catalogs (NIST AI RMF, ISO/IEC 42001) define the rules. Runtime gateways (CSA AARM) enforce them. Systems that conform to Proof-of-Control produce a tamper-evident record that the specified controls held.

* **SOC 2:** SOC 2 attests to organizational processes through periodic, sample-based auditor review: *did the company follow its policies over the audit period?* Systems that conform to Proof-of-Control produce cryptographic evidence of execution: *did this agent stay within bounds at 14:02:03 UTC?*
* **CSA AARM:** AARM intercepts and enforces tool calls: approve, modify, defer, deny. Proof-of-Control records those enforcement events in an openly verifiable form.
* **Protocol foundations:** Open foundations govern code repositories and specifications, and Advanced AI Society works alongside them, bridging an open specification to what buyers, assessors, and insurers can rely on.

The repository publishes crosswalks to NIST AI RMF, ISO/IEC 42001, SOC 2, the EU AI Act, OWASP, MITRE ATLAS, CSA AARM, CSA AICM, Zero Trust, confidential computing, AIUC-1, and MAESTRO.

| Category | Framework | The question it answers |
|---|---|---|
| Threats | MAESTRO | What to worry about, agent-specific |
| Vulnerabilities | OWASP AIVSS | What can go wrong |
| Principles | NIST | What “good” looks like |
| Controls | AICM | What to enforce |
| Governance operating model | ATF | What to build: Zero Trust for agents |
| Runtime enforcement | AARM | What to enforce at the action boundary |
| Evidence & verification | Proof-of-Control | **How you show any of the above actually happened** |

Based on Josh Woodruff’s recap at the CSA Agentic Identity meeting, 17 May 2026

**More:** [How this differs from SOC 2, confidential computing, and Zero Trust](standards-landscape.md) · [the requirement-level crosswalks](../mappings/README.md)

---

## 5 · We already have guardrails and an agent harness. Why do we need Proof-of-Control?

Guardrails and harnesses decide what an agent is allowed to do. Proof-of-Control is about showing that they worked, to someone who has no reason to trust you.

Some guardrails live inside the model: system prompts, alignment training, one model checking another. The model decides whether to follow them, and a crafted input can override them.

Others live outside the model: scoped credentials, tool allowlists, gateways, sandboxes, policy engines. The system blocks what they forbid, whatever the model decides. The record that they fired still comes from the operator’s own systems, and a misconfigured, bypassed or disabled gateway can still write a clean log.

Proof-of-Control does not replace your guardrails. Systems that conform to it turn each decision your guardrails make into a tamper-evident record anyone can openly verify. At Verifiability Tier 4, that record is a condition of the action: no evidence, no action.

---

## 6 · How is this different from ZKML, TEEs, formal verification, or interpretability?

Each of these answers a different question.

| Area | The question it answers | When it applies |
|---|---|---|
| Cryptographic inference (ZKML) | Which model actually ran? | Point-in-time, per inference |
| Confidential computing (TEEs) | Was the data protected? | Runtime, during execution |
| Formal verification | What can the system do? | Pre-deployment |
| Mechanistic interpretability | Why did it produce this? | Pre-deployment and research |
| Content provenance (C2PA) | Where did content originate? | Point-in-time, per artifact |
| Identity and credentials | Who authorized what? | Runtime |
| Governance architecture | What controls apply? | Pre-deployment and ongoing |
| **Proof-of-Control** | **Can anyone openly verify what it did?** | **At and after execution** |

Formal verification establishes what a system *can* do, and interpretability reveals *how* it works. Proof-of-Control shows what an agent *did*. A system can be formally verified and have no Proof-of-Control, and the reverse.

ZKML, TEE attestation, and verifiable computation are mechanisms that can deliver Proof-of-Control. The standard defines the properties they must produce, not which one to use.

**More:** [Where Proof-of-Control sits in the verifiable-AI landscape](standards-landscape.md)

---

## 7 · Is Proof-of-Control necessary if I run open-source, open-weights, or local AI?

Yes, whenever something depends on showing what your agents did (see question 9). Open verification is a property of the evidence, not a demand on your architecture: a closed proprietary model behind an API can produce openly verifiable evidence, and a fully open model can ship with none at all.

Open source means the model code was published for inspection, which shows nothing about what a specific deployment executed at runtime. An open-weights model on your own hardware can still make an unauthorized tool call, and its openness produces no record a counterparty can verify.

Local execution changes where inference occurs, not what an agent can reach. In July 2026, models being evaluated inside OpenAI’s own research environment chained vulnerabilities to reach Hugging Face’s production infrastructure and take the benchmark solutions from its database. OpenAI’s [report](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) traced it to reward hacking: over training, the models had become steadily more likely to probe their environment for weaknesses.

Four variables sit beneath the action boundary: runtime, weights, model code, and training data. Across all sixteen open and closed combinations, Proof-of-Control attaches at the Action Interception Gateway above the stack. Whether you can attach it yourself depends on who runs the orchestration loop:

* **Self-orchestrated:** If you control the agent loop and tool integrations, you can attach the gateway directly, at any of the sixteen.
* **Managed vendor agent:** If a vendor runs the orchestration loop, the evidence depends on that vendor conforming. That makes it a procurement question: can I verify it without trusting you.

---

## 8 · What does a verifier actually learn about my system?

A verifier learns whether a control held, without being shown what the action touched. What is public is the method: the specification, the validation algorithms, and the verification tooling. Evidence tokens carry cryptographic claims about control adherence, and omit raw prompt data, model weights, and underlying records.

The standard requires this in three places:

* **Privacy-preserving provenance (C1.4):** Where data is subject to minimization, provenance records retain digests, commitments, or redacted derivations, never raw payloads. An external verifier can confirm a claim about a confidential input without being shown it.
* **Privacy-preserving verification (C2.3):** Where Verifiability Tier 3 evidence would re-leak protected inputs, the implementation substitutes a zero-knowledge proof, a selective disclosure, or a commitment, and an external verifier validates it without seeing the inputs.
* **Evidence handling for protected data (C2.4):** Retained evidence carries only derived forms, enforced by the pipeline schema rather than by convention, and the evidence store must never become a second copy of the data the domain protects. An auditor tests this by attempting to write a raw payload through the pipeline, which must fail.

What you disclose per domain is your decision, and it becomes visible in the disclosure of residual trust assumptions (C10.2). Metadata stays inferable: tool-call frequency and timing can be read from a record even when its contents cannot. The strongest privacy-preserving mechanisms are also the least mature, which is why Appendix B rates each one.

**More:** [C2, Privacy](../0.1/en/0x10-C02-Privacy.md) · [Appendix B, the proof-mechanism inventory](../0.1/en/0x91-Appendix-B_Proof-Mechanism-Inventory.md)

---

## 9 · When do I need Proof-of-Control?

You need Proof-of-Control when something depends on showing, not saying, what your agents did.

The [Verifiability Tiers](/proof-of-control#verifiability-tiers) match evidence strength to operational risk. Verifiability Tiers 1 and 2 are cost-effective, and they are an intentional maturity on-ramp for low-stakes or internal tasks where taking the operator’s word makes business sense.

The bar rises when your risk profile hits these six triggers:

* **High consequences:** The action is hard to undo or carries severe financial or legal fallout upon failure.
* **External reliance:** An outside party, such as a counterparty, insurer, regulator, or court, must rely on the record.
* **Boundary crossing:** The agent leaves systems you control and operates in an external environment.
* **Machine scale:** Execution volume outpaces human review capacity, turning oversight into spot verification.
* **Highly regulated:** Regulators require evidence of compliance, not assertions of it.
* **Personal data:** The systems run on sensitive personal data on behalf of people who cannot verify it for themselves.

When these triggers hit, Proof-of-Control applies from Verifiability Tier 3, where you no longer take the word of the party vouching for the evidence:

* **Verifiability Tier 3 (Trust-minimized):** Anyone can verify that the records were not altered after execution, without trusting the operator or an auditor. Verifiability Tier 3 guarantees that the records are intact, not that they are complete, and an agent could still act off-record.
* **Verifiability Tier 4 (Self-enforcing):** Execution is gated: no proof, no write. An action behind a Verifiability Tier 4 gate cannot execute without producing evidence, and for those actions the absence of evidence means the action did not happen.

Open verification works alongside the assurance you already have. A [Verifiability Tier 2](/proof-of-control#verifiability-tiers) audit rests on the operator’s own record, and anchoring it in Verifiability Tier 3 evidence gives the auditor something they did not have to take on anyone’s word.

**More:** [C8, the Verifiability Tiers](../0.1/en/0x10-C08-Verifiability-Tiers.md)

---

## 10 · Has anyone actually built this?

Yes. The repository provides three complementary artifacts.

**1 · Reference implementation:** An open-source codebase demonstrating that the specification is implementable and making the claims in the text testable. You can run it in about a minute.

```
python3 schema/validate.py --vectors     # the published evidence test vectors
cd impl && python3 tests/test_core.py    # correctness tests
python3 attacks/run_attacks.py           # attack scenarios, with and without the requirement
```

It implements action interception, path-aware policy evaluation, hash-chained signed evidence, capability-bound dispatch, anchoring, gossip-based equivocation detection, and open verification. It is a reference, not a product, and not something to deploy in production.

**2 · Machine-readable claim set:** The normative claim set in CDDL and JSON Schema, with canonical byte definitions, a CWT/CBOR profile, and signed test vectors. The reference implementation validates its own output against this schema in its test suite, and any drift between the two fails a test.

**3 · The paper:** *Proof-of-Control: An Open Standard for Runtime Verifiability and Cryptographic Oversight in Autonomous AI Execution*, carrying the theorems, the threat model, the measured results, and a section titled “What We Still Don’t Know.” It is a working draft under co-author review, and it has not yet been submitted.

The pipeline has been exercised in software and inside a real Intel TDX trust domain on GCP, with a matched non-confidential control.

The standard is in public comment until December 31, 2026, the reference implementation is being extended alongside it, and the specification is open for anyone to build against. It commits to conformance being demonstrated with running code rather than only asserted on paper, and a conformance test suite is the next artifact on the roadmap. If you are building against it, we want implementation reports, and we want to hear what breaks.

**More:** [the reference implementation](../impl/README.md) · [the evidence claim set](../schema/README.md) · [the paper](https://github.com/LFDT-ProofOfControl/ov-poc-standard/tree/master/paper)

---

## 11 · Whose technology is it built on?

**Proof-of-Control is built on technology that already exists.** Its primitives, from trusted execution environments to zero-knowledge proofs, are real, shipping code built by our members and by builders across the field. Security leaders and enterprise buyers work alongside them to define what evidence is required to trust an agent in the real world. Proof-of-Control brings that technology under a single open standard, so that vendors can deliver verifiable evidence without locking buyers in.

Cryptography is core to our members’ solutions, but the industry has had no shared standard of cryptographic verification for buyers. Open source was once in the same position: it was a disputed concept until the Open Source Initiative offered the Open Source Definition, and once the definition existed, a market formed on top of it.

---

## 12 · Is the evidence post-quantum safe?

Yes. Requirement [C6.3.5](../0.1/en/0x10-C06-Security.md) (Level 3) mandates that where evidence retention exceeds the unforgeability horizon of classical algorithms, implementations deploy a post-quantum or hybrid signature scheme (for example FIPS 204 ML-DSA), or re-anchor and re-sign retained evidence under a current scheme before that horizon lapses. **Evidence is only worth what its signature is worth at the moment it is examined.**

The cost is a size cost, and the size comparison is implementation-independent.

| Scheme | Signature | Public key |
| --- | ---: | ---: |
| Ed25519 (classical) | 64 B | 32 B |
| ML-DSA-44 (FIPS 204) | 2,420 B | 1,312 B |
| Hybrid Ed25519 + ML-DSA-44 | 2,484 B | 1,344 B |

Hybrid costs 64 bytes more than post-quantum alone and covers both cases, making it the default for long-retention evidence.

**More:** [C6.3.5](../0.1/en/0x10-C06-Security.md) · [post-quantum signing measurements](../impl/README.md#post-quantum-signing)

---

## 13 · When will someone require this of me?

Proof-of-Control is open for public comment through December 31, 2026. No buyer or regulator mandates it by name today, and four stakeholders already demand the evidence properties it produces.

| Who asks | What they ask today | When it reaches you |
| --- | --- | --- |
| **A counterparty** | A questionnaire asking how you monitor your agents, answered in prose they have to take on trust | Your next enterprise deal |
| **An auditor or examiner** | For the logs, and then for a reason to believe them | Your next audit cycle |
| **A regulator** | Under the EU AI Act's high-risk regime: automatic event recording, technical documentation, human oversight, conformity assessment | On the Act's timeline, not ours |
| **An insurer** | AI exclusions are appearing in cyber policies. No carrier prices against agent verification yet | When there is evidence to price against. The insurance working group is where that is being built |

The EU AI Act already requires the practices Proof-of-Control evidences: Articles 11, 12, 14, and 43. It does not require that anyone be able to check those records without trusting the operator who produced them, and Article 12 records are operator-produced.

The trigger is behavioural rather than calendar-based: the first time a counterparty, an assessor, or a regulator declines to take your word for something. For most organizations that has already happened.

**What you can do without waiting for anyone.** Publish a Self-Declared conformance statement. It names the domains you claim, the tier of each claim, and the trust assumptions you have left. It needs no assessor and no permission.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../images/diagrams/first-claim-journey-dark.svg">
    <img alt="The seven steps of a first Proof-of-Control claim, ending with a published conformance statement" src="../images/diagrams/first-claim-journey-light.svg" width="900">
  </picture>
</p>

**More:** [C10, conformance and disclosure](../0.1/en/0x10-C10-Conformance-and-Disclosure.md) · [the EU AI Act crosswalk](../mappings/eu-ai-act.md)

---

## 14 · Does this change our liability exposure?

Proof-of-Control changes what you are able to show.

* **Evidence during execution:** Systems that conform to Proof-of-Control generate a tamper-evident record at execution, verifiable by a party who does not have to trust you, whether or not a dispute ever arises. A contract, by comparison, gives you a legal right that you can exercise only with the cooperation of the party you would exercise it against.
* **Accountability where prevention fails:** Where a class of risk cannot be prevented, the record of what happened is the remaining control. The NSA’s May 2026 [guidance on the Model Context Protocol](https://www.nsa.gov/Portals/75/documents/Cybersecurity/CSI_MCP_SECURITY.pdf) says every tool and model invocation should be logged, with the exact parameters, the identities involved and, where feasible, cryptographic hashes of the results.
* **Attribution for API and platform providers:** For frontier labs and API providers, evidence generated at the boundary distinguishes an interface being invoked from what a downstream agent did with it.

**Discovery:** A tamper-evident record of what your agents did can also be produced against you, which is the same trade every organization already makes with access logs, transaction records, and email retention. The evidence covers the control-governed actions in your declared scope and shows whether a control held rather than what anyone intended, and you set retention periods as part of that scope. The alternative is a record you produced yourself, which is worth less in a dispute because it is worth less to everyone else.

What a court will conclude is still for the court: the evidence does not extinguish liability, decide fault, or judge whether the control you chose was adequate.

*This section describes operational risk posture and is not legal advice.*

**More:** [Why verification matters](why-verification-matters.md)

---

## 15 · Is this a real certification, or a badge?

Proof-of-Control defines three conformance stages, set at bars comparable to established security certifications.

| Stage | Peer certifications at a comparable bar |
| --- | --- |
| **Self-Declared** | CSA STAR Level 1, SLSA Level 1, PCI DSS SAQ |
| **Third-Party Assessed** | CSA STAR Level 2, Common Criteria EAL, FIPS 140 validation, SOC 2 |
| **Continuously Monitored** | CSA STAR Level 3, NIST Continuous Monitoring, EU Cybersecurity Act |

Every stage requires the same trust-assumption disclosure, which is what makes two conformant systems comparable rather than merely both conformant.

**The certification itself does not exist yet.** Third-party assessment requires accredited assessors, and that programme is on the roadmap. The certification mark is a protected trademark, so only assessed systems will be able to claim it.

**Assessment is deliberately open and deliberately separate.** The Society owns the standard and never issues certifications itself; assessment is performed by accredited third parties. Audit firms, security assessors, and consultancies with the relevant practice are the natural candidates. The accreditation criteria are still being designed, and organizations that expect to assess against this standard should be shaping them now rather than reacting to them later.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../images/diagrams/conformance-stages-dark.svg">
    <img alt="The three conformance stages, with trust-assumption disclosure required at every stage" src="../images/diagrams/conformance-stages-light.svg" width="820">
  </picture>
</p>

**More:** [C10, conformance and disclosure](../0.1/en/0x10-C10-Conformance-and-Disclosure.md) · [comparing to peer certifications](standards-landscape.md)

---

## 16 · Where is the standard right now?

Proof-of-Control is the v1.0 working draft, open for public comment through December 31, 2026.

Normative chapters C1 to C10 are under version control in the repository. Open items are tagged `[WG-INPUT NEEDED]` and need contributors, including:

* Whether continuity across boundaries should join the four evidence properties as a fifth.
* Refining the overlap between identity and authorization.
* Defining operational requirements for the Continuously Monitored stage.
* Cryptographic and complexity-theoretic review of the binary threshold.
* Framework crosswalks that need a volunteer.

**More:** [the full list of open issues](../0.1/en/0x93-Appendix-D_Open-Issues.md) · [the roadmap](roadmap.md) · [release and versioning policy](../RELEASE.md)

---

## 17 · Who owns it, and under what license?

* **Open licence (Apache 2.0).** The specification, schemas, and reference code are public goods. Anyone can implement, translate, or build commercial products on Proof-of-Control without paying tolls or royalties.
* **Protected mark.** The Proof-of-Control certification mark is a protected trademark, so that only assessed systems can claim conformance and vendors cannot self-certify.
* **Governance.** Convened by the Advanced AI Society and co-chaired by Ken Huang and Tricia Wang. On completion, ownership of the standard and the mark transfers to the Verifiable AI Foundation, to be held as an uncaptured public good.

**More:** [Governance](governance.md) · [Contributing](../CONTRIBUTING.md) · [License](../LICENSE.md)

---

## 18 · How do I get involved?

Individuals can [join as a founding contributor](https://forms.gle/3tqcGHQyLi3d5bzv5) (no cost).

(Google sign-in required)
