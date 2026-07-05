# High-Density Design Skills

This repository collects reusable Codex skills for designing dense, decision-heavy product pages without deleting important content.

The first skill is based on a real pricing/payment page redesign decision process: preserve all copy, reduce visible clutter, and move supporting information into better disclosure layers such as card-level hover, compact rotating copy, calmer footer controls, and verified light/dark states.

## Included Skills

### `high-density-payment-page-design`

Path:

```text
skills/high-density-payment-page-design
```

Use this skill when redesigning:

- pricing pages
- payment pages
- checkout or upgrade screens
- subscription comparison pages
- high-information-density landing sections
- feature comparison tables that must fit above the fold

The skill helps an agent make choices like:

- keep plan name, price, CTA, and comparison rows visible
- move long plan descriptions into whole-card hover tooltips
- include free plans inside the same comparison grid
- replace dot pagination with compact left/right controls
- use rotating copy for supporting value propositions
- move language, region, theme, legal, and payment-method details into a quiet bottom strip
- verify light mode text contrast, especially inactive toggle states
- use subtle damped card hover motion without letting reveal animations block transforms
- validate the page in a real browser instead of trusting static CSS edits

## Why This Exists

Dense commercial pages often fail in one of two ways:

1. They keep every sentence visible and become visually exhausting.
2. They delete useful context and become too shallow to support a purchase decision.

This skill encodes a third approach: keep the content, but change the presentation layer.

## Suggested Prompt

```text
Use $high-density-payment-page-design to redesign this pricing page without reducing its content.
```

## Installation

Install or reference the skill path from this repository:

```text
YongstVenti/high-density-design-skills/skills/high-density-payment-page-design
```

For manual local use, copy the skill folder into your Codex skills directory:

```text
~/.codex/skills/high-density-payment-page-design
```

On Windows, the equivalent is typically:

```text
C:\Users\<you>\.codex\skills\high-density-payment-page-design
```

## Repository Structure

```text
.
├── README.md
└── skills
    └── high-density-payment-page-design
        ├── SKILL.md
        └── agents
            └── openai.yaml
```

## Design Philosophy

The core rule is simple:

> Do not solve density by deleting value. Solve it by changing disclosure.

