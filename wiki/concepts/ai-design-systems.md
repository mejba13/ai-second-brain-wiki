---
title: "AI Design Systems"
tags: [ai-design, ui-ux, design-systems, workflow]
---

# AI Design Systems

A methodology for creating persistent, documented design rules that AI coding assistants can reference for all future work — solving the consistency problem where individual AI design fixes erode as new features revert to generic styling.

## The Consistency Problem

When AI generates code, it defaults to safe, generic styling. One-off design refreshes ("make this look better") don't persist: every new feature added by AI reverts to default, creating visual inconsistency. A beautifully themed button exists alongside a default gray dropdown.

## The Two-Document Solution

A complete AI design system requires two documents saved in the project:

### 1. Design Concept (the "why")
Captures aesthetic direction, emotional qualities, and guiding principles:
- Design philosophy (2-3 sentences)
- Visual metaphor (real-world feeling/environment)
- Typography principles (heading personality, body text philosophy)
- Color philosophy (mood, attention guidance)
- Spacing & layout (density, white space strategy)
- Motion & interaction (animation personality)

### 2. Design System Specification (the "what")
Exact implementable values:
- **Typography scale**: Sizes, weights, letter-spacing, line-heights for each hierarchy level
- **Spacing scale**: Base unit, xs through xl, section/card/button padding
- **Color palette**: Hex values for background, surface, primary, secondary, text, borders, accents, semantic colors
- **Shadows**: Subtle, medium, elevated, focus ring
- **Border radius**: Small, medium, large, full
- **Transitions**: Fast, medium, slow with easing functions

## Usage Pattern

Reference both documents in every design-related prompt to [[Claude Code]]:
- Adding features: "Create this component following design-system.md"
- Fixing styling: "Update this section to match our design system"
- New pages: "Build this page following the design concept and system"

Design drift stops because AI has consistent reference material for every decision.

## The Design Vocabulary

Specific terms produce specific AI results. Key vocabulary:

| Term | Controls |
|---|---|
| Contrast | Emphasis and visual weight |
| Information hierarchy | Importance ordering |
| Spacing / white space | Breathing room and grouping |
| Typography attitude | Emotional tone |
| Color temperature | Mood (warm/cool) |
| Elevation | Depth through shadows |
| Saturation | Vibrancy level |

## Scope

This approach handles "the 80% of design work that involves applying established patterns consistently." Professional designers still needed for complex brand identity, sophisticated interaction design, and research-driven UX decisions.

## See Also

- [[Claude Code]]
- [[AI App Design Systems Guide|AI Gave You Coding. Now It Gives You Design.]]
