# Product Spec

## Product Name
Stance Graph

## Product Statement
Stance Graph is a network mapping and evidence-grounded simulation tool for understanding stakeholders, their relationships, and their topic-level positions.

## Core Use Case
A user selects a person in an ecosystem map, reviews their stance history and evidence, then runs a conversation or rehearsal simulation for a specific topic or meeting.

## Jobs To Be Done
- Understand who matters in a given ecosystem
- Understand what each person likely cares about
- Prepare for meetings, persuasion, and negotiation
- Compare expected reactions across multiple stakeholders

## Product Pillars
1. Graph clarity
2. Evidence traceability
3. Useful rehearsal
4. Controlled speculation

## Non-Goals for MVP
- perfect digital cloning
- broad autonomous crawling
- voice-first interaction
- enterprise collaboration

## Primary Loop
1. Open map
2. Select actor
3. Inspect stance/evidence
4. Ask simulation question
5. Review answer + evidence + confidence
6. Adjust strategy

## Output Types
- stance summary
- predicted objections
- meeting rehearsal dialogue
- stakeholder comparison
- persuasion suggestions

## Requirements

### Functional
- render graph of people/orgs/topics
- inspect node metadata
- display evidence-linked stance cards
- run single-person simulation
- show confidence labels
- search/filter graph
- import/export dataset

### UX
- graph must remain readable with small datasets
- evidence should be one click away from any claim
- simulation panel should visually distinguish fact vs inference vs prediction

### Technical
- static frontend prototype first
- local JSON dataset for initial version
- replaceable simulation backend later

## Success Signals
- users can explain a stakeholder in under 3 minutes
- users report rehearsal usefulness before a meeting
- users trust the evidence panel more than raw generated answers
