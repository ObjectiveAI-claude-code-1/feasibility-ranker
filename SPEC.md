# Feasibility Ranker

A vector function that ranks startup ideas by how feasible they are to build and scale.

## Input Schema

The input is an object with an `items` field containing an array of startup idea items to rank.

Each item is one of:
- A **string** (plain text pitch or description)
- A **multimodal part** (an image, audio clip, or video)
- An **array** of strings and/or multimodal parts (a composite item)

```json
{
  "items": [
    "An AI-powered personal stylist...",
    "Yet another to-do list app..."
  ]
}
```

## Output

A vector of scores (one per item) that sum to ~1, representing the relative feasibility of each idea.

## Evaluation Criteria

Evaluate each idea on three dimensions:

### 1. Technical Feasibility
- Does the technology exist to deliver on the promise?
- Does it require breakthroughs or use proven technologies?
- Is technical complexity proportionate to likely team size?
- Are there clear technical paths to building the product?

### 2. Operational Feasibility
- Are there supply chain, logistics, or operational challenges?
- Does it face regulatory hurdles or compliance complexity?
- Can it scale without proportional operational burden increases?
- Are there hidden operational nightmares?

### 3. Capital Efficiency
- What resources are required for initial validation?
- Can it bootstrap or achieve proof points without massive funding?
- Is there a path to demonstrating value before significant capital?
- Does it have reasonable unit economics potential?

Rank ideas from most feasible to least. Favor ideas leveraging proven technologies with clean operational models.