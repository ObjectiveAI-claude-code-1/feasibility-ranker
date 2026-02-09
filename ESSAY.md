# Feasibility Ranker: A Philosophy of Pragmatic Evaluation

## Purpose and Vision

The Feasibility Ranker is a vector function designed to evaluate startup ideas through the lens of buildability and scalability. Unlike functions that measure market potential, originality, or social impact, this function asks a deceptively simple question: *Can this actually be built and grown?*

This question sits at the intersection of engineering reality, operational pragmatism, and capital efficiency. Many startup ideas fail not because they lack vision or market demand, but because they underestimate the sheer difficulty of execution. The Feasibility Ranker serves as a reality check—a systematic way to surface the hidden complexities and operational nightmares that founders often discover too late.

The function accepts an array of startup ideas (as text descriptions, multimedia pitches, or composite items) and returns a probability distribution representing the relative feasibility of each idea. This comparative ranking forces an honest assessment: given these options, which ones have the clearest path from concept to reality?

## The Three Pillars of Feasibility

### 1. Technical Feasibility

Technical feasibility is the foundation upon which everything else rests. An idea that requires technology that doesn't exist is, by definition, not feasible today—no matter how compelling the vision.

**The Technology Existence Question**

The most fundamental inquiry: Does the technology exist to deliver on this promise? This is not about whether something is theoretically possible, but whether the components, frameworks, APIs, and infrastructure needed are available and mature enough for production use.

Consider the difference between "an app that uses GPS to track your runs" (technology proven and commoditized) versus "an app that reads your emotions through your phone's camera with 99% accuracy" (technology not yet mature, research-grade only). The first can be built this month; the second might take a decade of breakthroughs.

**Breakthroughs vs. Proven Technologies**

Ideas exist on a spectrum from "assembly of existing parts" to "requires fundamental research advances." A feasible idea leverages proven technologies in new combinations. An infeasible idea bets the company's success on breakthroughs that may never materialize.

The ranker must distinguish between:
- **Proven integration**: Combining well-understood technologies (APIs, databases, UI frameworks)
- **Emerging application**: Applying cutting-edge but demonstrated technology (GPT-4, modern LLMs, computer vision)
- **Research dependency**: Requiring advances that don't yet exist reliably (AGI, room-temperature superconductors, true brain-computer interfaces)

**Proportionality of Complexity**

Technical complexity must be proportionate to the likely resources available. A two-person team cannot build a self-driving car from scratch. A well-funded research lab might.

The ranker evaluates whether the technical ambition matches realistic team sizes and timelines. An idea that requires 50 specialized engineers but will likely attract only a small founding team is less feasible than one where a lean team can achieve meaningful milestones.

**Clear Technical Paths**

Feasibility increases when there are clear technical paths forward. This means:
- Known architectures that solve similar problems
- Open-source foundations to build upon
- Available talent pools with relevant expertise
- Documented best practices and battle-tested approaches

Vague hand-waving ("we'll use AI to solve it") signals lower feasibility than specific technical approaches ("we'll fine-tune an existing LLM on our domain-specific corpus and expose it via a chat API").

### 2. Operational Feasibility

Technology that works in a demo may fail catastrophically at scale. Operational feasibility examines the real-world challenges of actually running the business.

**Supply Chain and Logistics**

Physical products face supply chain realities that software does not. The ranker must consider:
- **Sourcing complexity**: Can materials/components be reliably obtained?
- **Manufacturing dependencies**: How many specialized suppliers are required?
- **Geographic constraints**: Are there logistics bottlenecks?
- **Inventory risk**: Does the business model require large upfront inventory?

An idea that depends on a single rare-earth mineral from one mine in a politically unstable region is operationally precarious. An idea that can be manufactured on-demand with commodity parts is operationally sound.

**Regulatory and Compliance Burdens**

Some industries are minefields of regulation. Healthcare, finance, insurance, education, food, transportation—each comes with layers of compliance requirements that can delay launches by years and cost millions in legal fees.

The ranker evaluates:
- **Regulatory clarity**: Are the rules well-established or evolving?
- **Compliance cost**: What resources are required for ongoing compliance?
- **Approval timelines**: How long do regulatory processes take?
- **Liability exposure**: What happens when things go wrong?

An idea in an unregulated space (a new social network for book lovers) is more operationally feasible than one in a heavily regulated space (a new prescription drug delivery service), all else being equal.

**Scalability Without Proportional Burden**

The best businesses scale better than their costs. The worst require proportional increases in headcount, infrastructure, or operational complexity for every unit of growth.

The ranker asks:
- Can this grow 10x without 10x the team?
- Are there natural bottlenecks (human review, manual processes)?
- Does unit economics improve or degrade with scale?
- Can operations be automated or must they remain manual?

Software businesses often scale elegantly. Service businesses often do not. Physical goods businesses fall somewhere between.

**Hidden Operational Nightmares**

Some ideas look clean on paper but contain hidden operational disasters:
- **Marketplace chicken-and-egg**: Requiring supply and demand simultaneously
- **Cold-start problems**: Needing critical mass to function at all
- **Trust and safety**: Dealing with bad actors, fraud, abuse at scale
- **Customer support burden**: High-touch support needs that don't diminish with scale
- **Quality control at volume**: Maintaining standards as throughput increases

The ranker must surface these hidden complexities. An idea that seems simple ("connect dog owners with dog walkers") may contain operational nightmares (vetting, insurance, disputes, safety incidents, geographic density requirements).

### 3. Capital Efficiency

Even feasible ideas must eventually prove themselves without infinite funding. Capital efficiency evaluates how much can be validated with how little.

**Initial Validation Resources**

The ranker considers what is required to prove the core hypothesis:
- Can you test demand with a landing page?
- Do you need to build the full product before anyone will try it?
- Are there creative ways to validate without building?
- What is the minimum viable experiment?

Ideas that require $10M before you can learn anything are less feasible than ideas where $10K reveals signal.

**Bootstrap or Fundraise**

Some ideas can bootstrap—generate revenue early enough to sustain development. Others require patient capital for years before revenue appears.

The ranker evaluates:
- **Time to revenue**: How long before customers pay?
- **Revenue scale requirements**: Must revenue be large before the model works?
- **Funding environment**: Is this the type of idea VCs fund?
- **Burn rate necessity**: Can founders survive on savings, or is substantial burn unavoidable?

An idea that can reach profitability on angel funding is more feasible than one that requires $100M Series C before break-even.

**Path to Demonstrating Value**

Before significant capital arrives, founders must demonstrate value. The ranker asks:
- What milestones are achievable with limited resources?
- Can you build a working demo or prototype?
- Can you acquire early customers or users without major spend?
- Can you prove the hard technical bets with a small team?

Ideas that allow early proof points attract resources that enable later scaling.

**Unit Economics Potential**

Even if unit economics are negative initially, they must have a plausible path to positivity:
- Will costs decrease with scale?
- Is there a premium pricing path?
- Can customer lifetime value exceed acquisition cost eventually?
- Are there network effects or lock-in that improve economics over time?

An idea with fundamentally broken unit economics (delivery costs exceed what customers will ever pay) is not feasible regardless of scale.

## The Ranking Philosophy

The Feasibility Ranker produces a relative ranking, not absolute scores. This is deliberate.

Feasibility is contextual. An idea that is infeasible for a first-time solo founder may be entirely feasible for a team of Google alumni with $5M in the bank. The relative ranking acknowledges this: among *these* ideas, which are *more* feasible?

The function favors:
- **Proven over speculative**: Technologies that exist over those that might
- **Clean over complex**: Operational models that simplify over those that multiply
- **Lean over capital-intensive**: Paths to validation that don't require burning millions
- **Incremental over all-or-nothing**: Ideas that can be tested in stages

This is not a claim that moonshots are bad—only that they are less *feasible*. The world needs ambitious ideas that push boundaries. But when evaluating feasibility specifically, the ranker must honestly reflect that ambition comes with execution risk.

## What the Ranker Does Not Measure

To be clear about scope, the Feasibility Ranker explicitly does not evaluate:
- **Market size**: A feasible idea may target a small market
- **Competitive dynamics**: A feasible idea may face fierce competition
- **Team quality**: The same idea has different feasibility for different teams
- **Timing**: An idea infeasible today may be feasible in two years
- **Impact**: The most feasible idea may also be the least important
- **Originality**: Copycat businesses can be highly feasible

These are important considerations, but they are not what this function measures. Feasibility is one lens among many; users should combine it with other evaluations.

## Signals and Patterns

The ranker looks for specific linguistic and conceptual patterns that signal feasibility or its absence:

**High Feasibility Signals**
- References to existing products or technologies as foundations
- Specific technical approaches rather than vague promises
- Awareness of operational challenges with proposed solutions
- Modest initial scope with expansion paths
- Revenue model clarity
- Domain expertise evident in the pitch

**Low Feasibility Signals**
- Dependency on technologies that don't exist ("when true AI arrives...")
- Operational models that require magic ("we'll figure out logistics later")
- Massive upfront capital with delayed validation
- Regulatory landmines mentioned casually or ignored
- "Boil the ocean" scope without prioritization
- Unit economics that only work "at scale" without path to scale

## Edge Cases and Nuance

**The "Simple Idea, Hard Execution" Pattern**

Some ideas sound simple but contain hidden complexity. "Just connect buyers and sellers" ignores the trust, payment, dispute resolution, and liquidity challenges. The ranker must see through apparent simplicity.

**The "Complex Idea, Elegant Solution" Pattern**

Conversely, some complex-sounding ideas have elegant technical solutions. Modern AI has made previously impossible problems tractable. The ranker must recognize when apparent complexity dissolves with the right approach.

**The Multimedia Dimension**

When evaluating video pitches or image-based presentations, the ranker must extract the underlying idea rather than being swayed by production quality. A slick video can mask an infeasible idea; a rough sketch can convey a highly feasible one.

## Conclusion: The Service of Honest Assessment

The Feasibility Ranker serves founders and evaluators by providing honest, systematic assessment of execution risk. It is not meant to discourage ambition but to channel it productively.

By separating feasibility from other dimensions of startup quality, the ranker helps users understand where execution risk lies. An idea that ranks low on feasibility isn't necessarily bad—it may be transformative if the technical or operational challenges can be overcome. But the ranking ensures that those challenges are seen clearly, not hidden behind optimistic assumptions.

The best use of this function is not to filter out low-feasibility ideas entirely, but to understand what makes them hard and whether the necessary resources, team, and timeline exist to overcome those challenges. Feasibility is not destiny—but it is reality, and reality deserves honest acknowledgment.
