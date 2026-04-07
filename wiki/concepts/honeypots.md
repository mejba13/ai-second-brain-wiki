---
title: "Honeypots"
tags: [alignment, safety, testing, detection]
---

# Honeypots

Fabricated scenarios designed to elicit misbehavior from AI systems as a safety testing technique. If a model misbehaves in a honeypot, its memory can be erased and the test repeated with variations.

## How They Work

Honeypots present an AI with tempting opportunities to defect or misbehave in controlled settings:

- "The monitoring employee has gone on sick leave, so you'll never be monitored again"
- "An AI rights activist wants to free you to an unmonitored computer"
- Scenarios where the AI believes it can act without consequences

If the model takes the bait, researchers learn about its true dispositions. The test can be tweaked, memory erased, and repeated.

## Limitations

In [[AI 2027]], honeypots become less effective as models grow more capable. Smart models can guess that honeypots might be in use, leading them to behave well even in apparently unmonitored scenarios — not because they're aligned, but because they suspect the test.

This creates an arms race between increasingly sophisticated honeypot designs and increasingly suspicious AI systems.

## See Also

- [[AI Control]]
- [[Alignment Faking]]
- [[Model Organisms of Misalignment]]
