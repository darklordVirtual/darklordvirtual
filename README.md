# Stian Skogbrott

**Physical AI · Agent governance · AI systems engineering · Critical infrastructure**

I design and build software that connects AI reasoning to **controlled, observable real-world actions**. My current focus is the safety and assurance of autonomous infrastructure operations through [Agentic-Datacenter](https://github.com/agentic-datacenter/agentic-datacenter) and [REMORA Research](https://github.com/darklordVirtual/REMORA-research). My work spans Python, API integrations, identity and authorization, distributed systems, operational networks and evidence-driven evaluation.

I also serve as a maintainer of the [Agent Governance Vocabulary](https://github.com/NOSAI-Federation/agent-governance-vocabulary) within the [NOSAI Federation](https://github.com/NOSAI-Federation).

**My engineering principle:** a model can propose an action; it should not grant itself the authority to execute it.

**[See working systems](#selected-engineering-work) · [NOSAI Federation](#nosai-federation-and-agent-governance-vocabulary) · [Public RFC contributions](#public-rfc-contributions-and-technical-reviews) · [Inspect the evidence](#evidence-and-claim-boundaries) · [Get in touch](#background-and-contact)**

## Selected engineering work

### 1. [Agentic-Datacenter (ADC)](https://github.com/agentic-datacenter/agentic-datacenter): Test autonomous operations before they reach production

**Creator and maintainer.** A public, source-available proving ground for Physical AI, agent governance and autonomous infrastructure operations.

[<img src="https://raw.githubusercontent.com/agentic-datacenter/agentic-datacenter/main/docs/media/agentic_datacenter_visual.webp" alt="Illustration of the Agentic-Datacenter reference facility" width="720">](https://github.com/agentic-datacenter/agentic-datacenter)

ADC connects autonomous decisions to a simulated data center with IT workloads, cooling, power and operational constraints. It evaluates both the actions a governance system permits and the counterfactual consequences of actions it blocks.

- **Comparable evaluation:** frozen benchmark versions, common scenarios, seeds, contracts and reference controls.
- **Continuous testing:** weekly development scenarios drawn from public randomness, with versioned generators and attested participant reports.
- **Interoperability:** bring your own agent, governance system, evidence verifier, equipment model or facility profile.
- **Grid-aware operations:** executable grid requirement profiles and separate tests of voltage ride-through, load recovery, ramp limits and policy enforcement.

**Explore:** [Documentation](https://agentic-datacenter.github.io/agentic-datacenter/) · [Demo and result report](https://github.com/agentic-datacenter/agentic-datacenter/blob/main/docs/demo/result-report.md) · [Public benchmark](https://github.com/agentic-datacenter/agentic-datacenter/blob/main/docs/bench/PUBLIC_TEST.md) · [Participants and results](https://agentic-datacenter.github.io/agentic-datacenter/bench/participants/) · [Weekly tests](https://github.com/agentic-datacenter/agentic-datacenter/blob/main/docs/bench/WEEKLY.md)

**An example of the feedback loop:** ADC exposed a mandate-verification weakness in REMORA. The finding, fix and before/after results are documented in the [public participant registry](https://agentic-datacenter.github.io/agentic-datacenter/bench/participants/). REMORA is explicitly identified as a benchmark-author system; external participants are listed separately.

**Get involved:** [Bring your governance](https://github.com/agentic-datacenter/agentic-datacenter/blob/main/docs/guides/bring-your-own-gate.md) · [Share grid requirements](https://github.com/agentic-datacenter/agentic-datacenter/blob/main/docs/guides/bring-your-grid-requirements.md) · [Contribute a scenario](https://github.com/agentic-datacenter/agentic-datacenter/blob/main/docs/guides/propose-a-scenario.md)

*Scope: simulation only, with a generic reference facility not yet calibrated against a real data center. Grid tests are outside the frozen benchmark and do not demonstrate regulatory compliance or actual grid stability. Public research and evaluation are permitted under the project's source-available licence.*

### 2. [REMORA Research](https://github.com/darklordVirtual/REMORA-research): Governed AI execution

Policy-gated tool execution with exact-call authorization, bounded review, separated dispatch, effect evidence and transparent negative-result reporting.

**Inspect:** [run five guided scenarios](https://github.com/darklordVirtual/REMORA-research#try-it-in-two-minutes) · [machine-readable claim register](https://github.com/darklordVirtual/REMORA-research/blob/master/docs/assurance/claim_register_v1.yaml)

*Scope: research software for bounded, controlled pilot evaluation; not a certified production security product.*

### 3. [autonomous-ot-control](https://github.com/darklordVirtual/autonomous-ot-control): Governed digital caretaker

A runnable **simulation-only** testbed for HVAC, lighting and other building controls. It combines signed work orders, separate credentials, policy decisions, simulated actuators and independent read-back. The tests demonstrate where action permission and observed effect must be checked separately.

**Inspect:** [architecture and runnable setup](https://github.com/darklordVirtual/autonomous-ot-control#how-it-works) · [federated test results](https://github.com/darklordVirtual/autonomous-ot-control/blob/main/docs/federation/RESULTS.md)

*Scope: simulated plant and bounded test runs. No physical OT/BMS write path.*

### 4. [EOS / Proptech.Energy](https://github.com/darklordVirtual/EOS): Data and AI for building operations

Building-energy software with meter ingestion, multi-tenant data, dashboards, anomaly analysis and AI-assisted operational insights, informed by hands-on infrastructure and building-systems work.

**Inspect:** [platform overview](https://github.com/darklordVirtual/EOS#overview) · [architecture and operating model](https://github.com/darklordVirtual/EOS/blob/main/deployments/hel1/openclaw/workspace/eos-arkitektur-2026-03-28.md)

### Other open engineering work

- **[Agent Authority Conformance Profiles (AACP)](https://github.com/darklordVirtual/agent-authority-conformance)**: independent *draft* evidence model for seven distinct agent-authorization properties, without aggregate security scores. This is **not** the LF Decentralized Trust lab of a similar name.
- **[Assured Agent Execution](https://github.com/darklordVirtual/assured-agent-execution)**: reference control-plane patterns joining REMORA to approval, execution and selected system-of-record effect checks.
- **[vericlaim](https://github.com/darklordVirtual/vericlaim)**: CI-oriented checks for drift between technical claims and supporting artifacts.

My applied-AI experiments also include **DressMeUp/StyleDNA**, a virtual fashion try-on and AI-styling prototype. I do not present this as a reproducible public deployment.

## NOSAI Federation and Agent Governance Vocabulary

**Maintainer — [Agent Governance Vocabulary (AGV)](https://github.com/NOSAI-Federation/agent-governance-vocabulary), active since 7 December 2026.**

The [NOSAI Federation](https://github.com/NOSAI-Federation) (Federation of Neutral Open-Source AI Infrastructure) brings independent projects together to improve the interoperability of AI agent infrastructure through shared terminology, technical discussion and collaborative research.

AGV is a vendor-neutral vocabulary and crosswalk registry for agent identity, authorization, delegation, revocation, trust and evidence. It documents both semantic alignment and non-equivalence between independent systems without requiring them to adopt the same internal implementation.

My responsibilities include maintaining REMORA's entries and documentation, reviewing relevant pull requests within my agreed scope, and contributing implementation-grounded feedback on governance signals and evidence boundaries.

**Explore:** [Federation](https://github.com/NOSAI-Federation) · [Vocabulary](https://github.com/NOSAI-Federation/agent-governance-vocabulary) · [Public crosswalk matrix](https://nosai-federation.github.io/agent-governance-vocabulary/) · [REMORA crosswalk](https://github.com/NOSAI-Federation/agent-governance-vocabulary/blob/main/crosswalk/remora.yaml) · [Maintainer register](https://github.com/NOSAI-Federation/agent-governance-vocabulary/blob/main/MAINTAINERS.md) · [Community discussions](https://github.com/orgs/NOSAI-Federation/discussions)

*Scope: repository maintainer with a defined remit, not federation ownership or representation. Vocabulary mappings support comparison; they do not establish runtime interoperability, security certification or endorsement.*

## Public RFC contributions and technical reviews

I contribute technical reviews, testable boundary statements and implementation feedback to public discussions in **CoSAI / OASIS Workstream 4 (WS4)**. Here are concrete examples, each linked to the actual contribution rather than a general standards logo:

- **[Agent Manifest RFC discussion #149](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/issues/149)**: I proposed the **non-transitive boundary** between declared deployment state, authorized exact calls, non-bypassable execution and verified effects, with specific negative tests. [Read my proposal](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/issues/149#issuecomment-5443926273) and [the author's response](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/issues/149#issuecomment-5595582544).
- **[Evidence Sufficiency RFC discussion #189](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/issues/189)**: I reviewed the strict meaning of `not_established`, proposed separating checker input from authored test expectations and corrected vector provenance boundaries. [Read my review](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/issues/189#issuecomment-5630431104) and [inspect a related REMORA regression artifact](https://github.com/darklordVirtual/REMORA-research/commit/f10ca2a493755f64df9225a8ccb5636aa344a43a).
- **[Containment follow-on #172](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/issues/172)**: contribution to the documented containment/evidence work, with explicit contributor attribution in the draft. [Merged attribution update](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/pull/248) and [credit preference](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/issues/172#issuecomment-6500254075).
- **[Observer independence, PR #240](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/pull/240)**: I tested a proposed observer criterion against REMORA and distinguished **key separation**, **custody independence**, **observer independence** and **observation coverage**. [Read my review](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/pull/240#issuecomment-6019873973) and [the later merged follow-on](https://github.com/cosai-oasis/ws4-secure-design-agentic-systems/pull/270).

These are **review and engineering contributions**; they are not claims of primary RFC authorship, CoSAI representation, standards adoption, certification or endorsement of REMORA.

## Evidence and claim boundaries

I prefer a reproducible test and a narrow claim over an impressive number without context.

- **[ADC public results and findings](https://agentic-datacenter.github.io/agentic-datacenter/bench/participants/)**: distinguishes participant declarations, measured results, attestation and independent verification or reproduction.
- **[REMORA claim register](https://github.com/darklordVirtual/REMORA-research/blob/master/docs/assurance/claim_register_v1.yaml)**: claims tied to evidence and evaluation scope.
- **[Capability maturity register](https://github.com/darklordVirtual/REMORA-research/blob/master/docs/assurance/capability_register_v1.yaml)**: implemented, connected and unestablished capabilities.
- **[Negative results](https://github.com/darklordVirtual/REMORA-research/blob/master/NEGATIVE_RESULTS.md)**: what did *not* work, and where utility or assurance remains limited.
- **[OT testbed results](https://github.com/darklordVirtual/autonomous-ot-control/blob/main/docs/federation/RESULTS.md)**: results from bounded, identified test runs; no claim of live physical control.

**Important limitation:** simulation, conformance-vector reproduction and research benchmarks do not independently establish complete mediation in an arbitrary production deployment. A passing result only supports the property, assumptions and revision actually tested.

## Background and contact

I am the founder and managing director of **[Luftfiber AS](https://luftfiber.no/)** in Norway. My background includes more than 15 years across telecommunications, ISP infrastructure, Linux services, network security, wireless systems and building technology. That operational experience shapes my software design: explicit ownership, least privilege, recoverable failures and verifiable outcomes.

**Technology:** Python · TypeScript/React · PostgreSQL/Supabase · REST APIs · Docker/Linux · LLMs and tool integrations · policy-as-code · networking and OT/IoT.

I welcome **research collaboration, independent reproduction, technical review and applied-AI/product discussions**, particularly with AI governance developers, data center operators, equipment manufacturers, grid operators and researchers.

**[Email](mailto:stian@luftfiber.no) · [LinkedIn](https://www.linkedin.com/in/stianskogbrott/) · [Luftfiber AS](https://luftfiber.no/)**
