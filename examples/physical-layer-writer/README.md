# Physical Layer Writer

An adaptation of [Founder Voice Ghostwriter](https://github.com/BayramAnnakov/founder-voice-ghostwriter) for investigative systems analysis.

## What Changed

The original skill is designed for founder storytelling and SEO content. This adaptation restructures it for a different format: sourced investigative analysis with mathematical modeling.

Key adaptations:

- **Fixed post structure** instead of freeform articles (Map of Period, Signals with feedback loop analysis, Strategy Patches, Limits and Confidence, Manipulation Analysis)
- **Fact check pipeline** with per-claim verification and audit trail
- **Risk scoring framework** (claim types A-F, legal/enforceability/defense scoring, 10-point binary checklist, 8 red lines)
- **Voice profile** calibrated for analytical writing (data-first, no superlatives, mixed sentence rhythm, accessible technical depth)
- **Publishing prep** stage with Substack formatting, source archiving via Wayback Machine, and distribution templates

## What Stayed The Same

The core process from Bayram's original skill carries through:

- **Interview extraction** is still the differentiator. The questions shifted from experience/story to thesis/data/systems, but the principle is identical: push for specifics, get real numbers, extract honesty.
- **Voice calibration** from example articles before writing anything.
- **Anti-patterns** (listicles, superlatives, CTA closings, uniform rhythm) all apply.
- **Refinement loop** with specific feedback, not vague approval.

## Results

Used to produce [The Physical Layer](https://alexnik2.substack.com), a Substack newsletter on water, energy, and compute infrastructure:

- **Post #01** ("You Can't Run a Network State on a Dry Aquifer"): 317 Substack views, 516 Reddit upvotes, 12 subscribers from zero
- **Post #02** ("The Overshoot Equation"): 5 mathematical models applied to USGS aquifer data, 31 factual claims verified, risk score 2/10

## How to Adapt This for Your Domain

1. **Replace the post structure** (Stage 4) with your publication's format. The Physical Layer uses Map/Signals/Patches/Limits/Manipulation. A financial newsletter might use Thesis/Evidence/Counter/Position/Disclosure.
2. **Calibrate the voice** (voice-guide.md) from your own published work. The interview question bank in the voice guide should match your domain (hydrology questions won't help a fintech writer).
3. **Set your red lines** (Stage 5). The Physical Layer has jurisdiction-specific restrictions. Your constraints will be different.
4. **Keep the Manipulation Analysis**. This is the strongest differentiator from generic AI content. Readers trust writers who disclose their framing choices.

## Installation

Copy the `physical-layer-writer` directory to your skills folder and adapt:

```bash
cp -r examples/physical-layer-writer ~/.claude/skills/physical-layer-writer
```

Then edit `SKILL.md` and `references/voice-guide.md` for your domain, voice, and constraints.

---

*By [Alex Nikolaev](https://alexnik2.substack.com). Based on [Founder Voice Ghostwriter](https://github.com/BayramAnnakov/founder-voice-ghostwriter) by [Bayram Annakov](https://linkedin.com/in/bayramannakov).*
