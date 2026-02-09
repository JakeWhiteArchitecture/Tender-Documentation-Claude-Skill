# Tender Documentation Generator

A Claude AI skill that generates comprehensive tender documentation lists for UK construction projects through structured conversation and drawing analysis.

This skill systematically identifies drawings, schedules, and specifications a project needs for tender.

## What It Does

Most tender documentation is scoped by gut feel. This skill replaces that with a structured process:

1. **Classifies your project** — sector, scale, work type, constraints
2. **Analyses your planning drawings** — using Claude's vision to identify materials, junctions, roof forms, openings, and features
3. **Derives the full documentation list** — every unique material junction, every opening-in-material combination, every roof detail, every schedule
4. **Walks through scope with the client** — so they see what was offered and decide what to include
5. **Outputs a formatted .xlsx** — the agreed tender documentation list, ready to use

The key insight: **every unique material junction requires at least one detail drawing.** Two materials on an elevation? That's manageable. Five materials? The junction count explodes. This skill tracks that combinatorial logic so you don't have to hold it all in your head.

## Who It's For

- Architectural Technologists and Architects running small practices
- Residential and small commercial projects (non-HRB)
- Anyone who's ever underscoped a tender package and regretted it

> **Disclaimer:** This skill is provided for educational purposes only. It is not a substitute for professional judgement. The documentation lists it generates are a starting point for consideration — not a definitive specification of what any particular project requires. Always apply your own professional competence and knowledge of the specific project circumstances when determining tender documentation scope.

## What's Included

```
tender-documentation/
├── SKILL.md                              # The skill definition (install this)
└── references/
    ├── baseline-resi-single.md           # Baseline list — residential single dwelling
    ├── baseline-resi-multi.md            # Baseline list — residential multi-occupancy
    ├── baseline-commercial.md            # Baseline list — commercial
    ├── junction-matrix.md                # Material-to-material junction reference
    └── roof-detail-matrix.md             # Roof type detail reference
```

## Installation

This is a **Claude AI skill**, not standalone software. To use it:

1. Clone or download this repository
2. In [claude.ai](https://claude.ai), go to **Settings → Profile → Custom Skills** (or add it to a Claude Project's knowledge base)
3. Upload the `SKILL.md` file and the `references/` folder
4. Start a conversation with: *"I need to put together a tender documentation list for a project"*

Claude will walk you through the classification, request your drawings one at a time, and build the list.

## How It Works

### Phase 1: Generate the Full Documentation List

The skill asks classification questions, then requests drawings one at a time. For each elevation, it systematically analyses:

- **Materials** — every distinct material visible
- **Junctions** — every pair of adjacent materials (horizontal, vertical, corner)
- **Openings per material** — windows and doors need material-specific head/cill/jamb details
- **Roof forms** — pitched, flat, mixed, with all associated details
- **Projections and features** — bays, balconies, canopies, chimneys, parapets
- **Below ground** — basement details if applicable
- **Party walls** — details per abutting structure, per level

It then identifies detail merger candidates (e.g., window head + eaves where they're close together) and presents them for your decision.

### Phase 2: Client Review and Scope Agreement

The full list is presented to the client. They decide what to include and exclude. The skill explains the risk of omitting each item. The final agreed list is output as a formatted Excel spreadsheet.

**Commercial protection:** The record shows the full scope was offered. If issues arise on site due to excluded documentation, the decision trail is clear.

## Key Principles

- **Architectural outputs only** — no consultant deliverables (structural calcs, SAP, acoustics)
- **No workmanship liability** — workmanship is always the contractor's responsibility
- **Confirm before adding** — visual observations are confirmed with the user before generating list items
- **Documents requested one at a time** — no multi-upload chaos
- **User decides** — the list is for consideration; professional judgement determines the final scope

## Example

> **You:** I need a tender documentation list for a two-storey residential extension.
>
> **Claude:** *[Asks classification questions, requests proposed planning drawings]*
>
> **Claude:** Looking at the rear elevation, I can see brickwork at ground floor with timber cladding above, a pitched roof with two flush rooflights, and bifold doors at ground floor. That material combination means we need junction details where the timber cladding meets the brickwork — both horizontal and vertical sections. Plus every window type needs details specific to its host material...
>
> *[Builds complete categorised list → client review → .xlsx output]*

## Contributing

This skill reflects a specific way of working — systematic, thorough, and grounded in UK residential/small commercial practice. If you work in a similar context and spot gaps or improvements, issues and PRs are welcome.

If you work in a different regulatory context (e.g., non-UK), consider forking and adapting the baseline lists and regulatory references for your jurisdiction.

## License

[MIT](LICENSE)

## Author

**Jake White MCIAT** — Chartered Architectural Technologist, [Jake White Architecture](https://www.jakewhitearchitecture.com)
