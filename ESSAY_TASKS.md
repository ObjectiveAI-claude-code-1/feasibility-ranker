# Feasibility Ranker: Task Definitions

This document defines the evaluation tasks that comprise the Feasibility Ranker function. Each task evaluates a specific dimension of feasibility, producing a score that contributes to the overall comparative ranking of startup ideas.

The function is a **vector function** that accepts an array of startup ideas and returns a probability distribution representing relative feasibility. Each task below evaluates all items in the input array, contributing to the final ranking.

---

## Task 1: Technology Existence Assessment

**Purpose**: Evaluate whether the core technology required to deliver on the startup's promise currently exists and is mature enough for production use.

**What to Consider**:
- Does the technology stack required actually exist today?
- Are the necessary APIs, frameworks, libraries, and infrastructure available?
- Is this technology proven in production environments, or is it research-grade only?
- Does the idea rely on off-the-shelf components or require custom breakthroughs?

**Scoring Guidance**:
- HIGH feasibility: The idea assembles existing, proven technologies (GPS tracking, payment APIs, standard databases, mature ML models)
- MEDIUM feasibility: The idea applies emerging but demonstrated technology (current-generation LLMs, computer vision, voice recognition)
- LOW feasibility: The idea requires technologies that don't reliably exist yet (AGI, emotion recognition with claimed accuracy, true brain-computer interfaces)

**Key Signals**:
- References to specific, existing technologies → higher feasibility
- Vague technological hand-waving ("AI will solve it") → lower feasibility
- Dependency on future breakthroughs → lower feasibility

---

## Task 2: Technical Complexity Proportionality

**Purpose**: Evaluate whether the technical ambition is proportionate to realistic resource constraints for a typical startup.

**What to Consider**:
- How large a team would be required to build the minimum viable product?
- Is this a multi-year, 50-engineer project or a lean 3-month build?
- Does technical complexity match what early-stage startups can realistically assemble?
- Are there natural simplification paths or must the full system exist to function?

**Scoring Guidance**:
- HIGH feasibility: A small team (2-5 engineers) could build an MVP in months
- MEDIUM feasibility: Requires a specialized team of 10-20 or significant time investment
- LOW feasibility: Requires large teams of specialized experts across multiple domains (robotics + ML + hardware + regulatory expertise simultaneously)

**Key Signals**:
- Modest initial scope with expansion paths → higher feasibility
- "Boil the ocean" requirements from day one → lower feasibility
- Clear technical architecture evident → higher feasibility
- Multiple simultaneous hard problems → lower feasibility

---

## Task 3: Technical Path Clarity

**Purpose**: Evaluate whether there are clear, known approaches to solving the technical challenges involved.

**What to Consider**:
- Do known architectures exist for similar problems?
- Are there open-source foundations to build upon?
- Is there an available talent pool with relevant expertise?
- Are there documented best practices and battle-tested approaches?

**Scoring Guidance**:
- HIGH feasibility: Well-trodden technical ground with many prior examples and known patterns
- MEDIUM feasibility: Novel combination of known approaches, or extension of existing solutions
- LOW feasibility: Requires inventing new approaches with no clear precedent

**Key Signals**:
- Specific technical approaches mentioned → higher feasibility
- "First of its kind" technology claims → lower feasibility
- References to existing similar systems → higher feasibility
- Unique technical challenges with no analog → lower feasibility

---

## Task 4: Supply Chain and Logistics Assessment

**Purpose**: Evaluate whether the idea faces significant supply chain, manufacturing, or logistics challenges.

**What to Consider**:
- Does this involve physical goods that require manufacturing?
- Are there dependencies on specialized components or rare materials?
- Does the business model require managing inventory, shipping, or physical distribution?
- Are there geographic constraints or logistics bottlenecks?

**Scoring Guidance**:
- HIGH feasibility: Pure software/digital product with no physical component
- MEDIUM feasibility: Physical product using commodity components with established supply chains
- LOW feasibility: Hardware requiring specialized components, complex manufacturing, or fragile supply chains

**Key Signals**:
- Software-only business → higher feasibility
- On-demand or dropship models → moderate feasibility
- Custom hardware or rare components → lower feasibility
- Inventory-heavy models → lower feasibility

---

## Task 5: Regulatory and Compliance Burden Assessment

**Purpose**: Evaluate the regulatory complexity and compliance burden the startup would face.

**What to Consider**:
- Does this operate in a heavily regulated industry (healthcare, finance, insurance, food, transportation)?
- Are the rules well-established or rapidly evolving?
- What approval timelines and compliance costs are involved?
- What liability exposure exists when things go wrong?

**Scoring Guidance**:
- HIGH feasibility: Unregulated or lightly regulated space (consumer apps, entertainment, B2B SaaS)
- MEDIUM feasibility: Regulated industry but with clear, navigable rules (e-commerce, certain fintech)
- LOW feasibility: Heavily regulated industry requiring lengthy approvals, licenses, or certifications (prescription drugs, medical devices, autonomous vehicles, banking)

**Key Signals**:
- Consumer software in unregulated space → higher feasibility
- Mentions of FDA, HIPAA, banking licenses → lower feasibility
- Regulatory awareness with mitigation plans → moderate feasibility
- Regulatory landmines casually dismissed → lower feasibility

---

## Task 6: Operational Scalability Assessment

**Purpose**: Evaluate whether the business can scale without proportional increases in operational burden.

**What to Consider**:
- Can this grow 10x without 10x the team or costs?
- Are there natural bottlenecks (human review, manual processes)?
- Does unit economics improve or degrade with scale?
- Can operations be automated or must they remain manual?

**Scoring Guidance**:
- HIGH feasibility: Software economics—marginal cost near zero, scales elegantly
- MEDIUM feasibility: Moderate operational leverage—some human involvement but automation possible
- LOW feasibility: Linear scaling—requires proportional headcount, manual processes, or physical presence for growth

**Key Signals**:
- "Platform" or "marketplace" with network effects → potentially higher (but see Task 7)
- Service business requiring human delivery → lower feasibility
- Per-customer manual work implied → lower feasibility
- Automated, self-service model → higher feasibility

---

## Task 7: Hidden Operational Complexity Detection

**Purpose**: Surface hidden operational nightmares that may not be immediately apparent from the pitch.

**What to Consider**:
- Marketplace chicken-and-egg problems (needing supply and demand simultaneously)
- Cold-start problems (needing critical mass to function at all)
- Trust and safety challenges (vetting, fraud, abuse at scale)
- Customer support burden that doesn't diminish with scale
- Quality control challenges at volume

**Scoring Guidance**:
- HIGH feasibility: Clean operational model without obvious hidden traps
- MEDIUM feasibility: Known operational challenges with proposed solutions
- LOW feasibility: Contains operational nightmares that are unacknowledged or handwaved

**Key Signals**:
- "Connect X with Y" marketplace models → examine for chicken-and-egg
- Trust-dependent services → examine for safety/vetting challenges
- Quality-sensitive offerings → examine for QC scalability
- Acknowledgment of challenges with solutions → higher feasibility
- "We'll figure it out" for hard operational problems → lower feasibility

---

## Task 8: Initial Validation Resource Requirements

**Purpose**: Evaluate what resources are required to validate the core hypothesis.

**What to Consider**:
- Can demand be tested with minimal investment (landing page, mockups)?
- Must the full product be built before anyone will try it?
- Are there creative ways to validate without building?
- What is the minimum viable experiment?

**Scoring Guidance**:
- HIGH feasibility: Can validate with <$50K and a few months (landing pages, mockups, manual MVP)
- MEDIUM feasibility: Requires meaningful build before validation but achievable with angel funding
- LOW feasibility: Requires $1M+ or years of development before any market signal is possible

**Key Signals**:
- Ability to "fake it before you make it" → higher feasibility
- Network effect dependency before value emerges → lower feasibility
- Regulatory approval before any testing → lower feasibility
- Incremental validation possible → higher feasibility

---

## Task 9: Path to Revenue Assessment

**Purpose**: Evaluate the timeline and requirements for generating revenue.

**What to Consider**:
- How long before customers would pay?
- Can it bootstrap or does it require years of patient capital?
- Is there a clear revenue model or is monetization deferred/unclear?
- Can founders survive on savings or is substantial burn unavoidable?

**Scoring Guidance**:
- HIGH feasibility: Revenue possible within months; could potentially bootstrap
- MEDIUM feasibility: Revenue within 1-2 years; requires seed/Series A but has clear path
- LOW feasibility: Revenue years away; requires multiple rounds before any monetization

**Key Signals**:
- Clear pricing mentioned → higher feasibility
- "Monetize later" or "figure out revenue at scale" → lower feasibility
- B2B with paying customers from start → higher feasibility
- Consumer app hoping for ads at massive scale → lower feasibility

---

## Task 10: Unit Economics Plausibility

**Purpose**: Evaluate whether the unit economics have a plausible path to positivity.

**What to Consider**:
- Will costs decrease with scale?
- Is there a premium pricing path?
- Can customer lifetime value exceed acquisition cost eventually?
- Are there network effects or lock-in that improve economics over time?

**Scoring Guidance**:
- HIGH feasibility: Unit economics work from day one or have clear path to profitability
- MEDIUM feasibility: Currently negative but with specific levers to improve (scale, pricing power, cost reduction)
- LOW feasibility: Fundamentally broken unit economics with no realistic path to positivity

**Key Signals**:
- Delivery/logistics costs exceed plausible pricing → lower feasibility
- High-margin software with low marginal cost → higher feasibility
- "Works at scale" without path to scale → lower feasibility
- Network effects that improve economics over time → higher feasibility

---

## Task 11: Holistic Feasibility Assessment

**Purpose**: Provide an overall holistic assessment that considers the cumulative effect of all dimensions and catches anything the individual tasks might miss.

**What to Consider**:
- What is the overall impression of buildability and scalability?
- Does the idea feel like a realistic venture or a moonshot?
- Are there patterns of feasibility or infeasibility across multiple dimensions?
- Does the pitch demonstrate practical awareness or wishful thinking?

**Scoring Guidance**:
- HIGH feasibility: Across dimensions, the idea feels grounded, buildable, and scalable with reasonable resources
- MEDIUM feasibility: Some challenges exist but they feel surmountable with good execution
- LOW feasibility: Multiple red flags, moonshot assumptions, or execution challenges that compound

**Key Signals**:
- Domain expertise evident in the pitch → higher feasibility
- Specific, actionable next steps → higher feasibility
- Vague on execution, specific on vision → lower feasibility
- Acknowledges challenges and has plans → higher feasibility
- Magical thinking about hard problems → lower feasibility

---

## Aggregation Notes

The Feasibility Ranker combines scores from all tasks to produce a probability distribution across the input items. The aggregation should:

1. Weight technical feasibility dimensions (Tasks 1-3) as foundational—an idea that fails technically cannot succeed operationally
2. Weight operational dimensions (Tasks 4-7) as execution reality—technology alone doesn't build companies
3. Weight capital efficiency dimensions (Tasks 8-10) as sustainability—even feasible ideas must be fundable
4. Use the holistic assessment (Task 11) as a sanity check on the component scores

Ideas that score consistently across dimensions should rank higher than ideas with mixed signals. An idea that is technically feasible but operationally nightmarish may be less feasible overall than one with moderate scores across all dimensions.

The output is relative ranking, not absolute judgment. Among the provided ideas, which have the clearest paths from concept to reality?
