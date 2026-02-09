# Feasibility Ranker

A vector function that ranks startup ideas by how feasible they are to build and scale.

## Overview

The Feasibility Ranker evaluates startup ideas through the lens of buildability and scalability. It answers the question: *Can this actually be built and grown?* Given a set of startup ideas, it returns a probability distribution representing the relative feasibility of each.

## Input

An object with an `items` array containing startup ideas to compare:

```json
{
  "items": [
    "A mobile app that helps users track their daily water intake...",
    "A smart water bottle with embedded sensors...",
    "An AI system that analyzes voice patterns to detect dehydration..."
  ]
}
```

Each item can be:
- A **string** (text pitch or description)
- An **image** (pitch deck slide, mockup, diagram)
- An **audio clip** (audio pitch recording)
- A **video** (video pitch presentation)
- A **composite array** of the above (e.g., text + images)

## Output

A vector of scores (one per item) that sum to ~1, representing the relative feasibility of each idea. Higher scores indicate greater feasibility.

## Evaluation Dimensions

The function evaluates each idea across 11 dimensions organized into three pillars:

### Technical Feasibility
1. **Technology Existence** - Does the required technology exist and is it production-ready?
2. **Technical Complexity Proportionality** - Is the technical ambition realistic for a typical startup?
3. **Technical Path Clarity** - Are there known approaches and patterns to follow?

### Operational Feasibility
4. **Supply Chain & Logistics** - Physical goods, manufacturing, and distribution challenges
5. **Regulatory & Compliance Burden** - Industry regulation and compliance complexity
6. **Operational Scalability** - Can it scale without proportional operational burden?
7. **Hidden Operational Complexity** - Chicken-and-egg, cold-start, trust/safety challenges

### Capital Efficiency
8. **Initial Validation Resources** - What's needed to test the hypothesis?
9. **Path to Revenue** - Timeline to generating revenue
10. **Unit Economics Plausibility** - Does the business math have a path to working?
11. **Holistic Assessment** - Overall feasibility considering cumulative effects

## What It Measures (and Doesn't)

**Measures:**
- Whether technology exists to deliver on the promise
- Proportionality of complexity to likely resources
- Clarity of technical implementation paths
- Supply chain and logistics challenges
- Regulatory and compliance burden
- Operational scalability characteristics
- Hidden operational nightmares
- Capital requirements for validation
- Path to revenue generation
- Unit economics plausibility

**Does NOT measure:**
- Market size or demand
- Competitive dynamics
- Team quality
- Timing considerations
- Social impact or originality
- Funding likelihood

## Signals

**High Feasibility Signals:**
- References to specific, existing technologies
- Clear technical architecture evident
- Software-only or digital products
- Unregulated or lightly regulated space
- Automated, self-service models
- Clear pricing and revenue model
- Domain expertise in the pitch

**Low Feasibility Signals:**
- Dependency on technologies that don't exist
- "Boil the ocean" requirements from day one
- Custom hardware with specialized components
- Heavily regulated industries without plans
- Marketplace chicken-and-egg problems
- "Monetize later" or unclear revenue model
- Magical thinking about hard problems

## Example Usage

Compare a set of startup ideas to understand which are most feasible to execute:

```json
{
  "items": [
    "A B2B SaaS tool for invoicing. Stripe integration, $29/month.",
    "An Uber for dog walkers. 20% commission on each walk.",
    "A marketplace for home repairs with escrow and guarantees."
  ]
}
```

Expected output: The invoicing SaaS would rank highest (proven tech, clear model), followed by dog walking (marketplace challenges but achievable), then contractor marketplace (complex verification, escrow, guarantees).
