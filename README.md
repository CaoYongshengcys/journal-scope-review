# journal-scope-review

An AI agent skill for pre-submission journal scope review of academic manuscripts. Prevents desk rejections by systematically checking whether a paper's contributions align with the target journal's scope before submission.

## Problem

Scope mismatch is the most common — and most preventable — reason for desk rejection. Authors frequently misjudge which journal their work belongs to, especially in fields like power systems and energy engineering where many journals have overlapping but distinct scopes.

Typical mistakes:
- Submitting a system-level planning paper to a device-level journal
- Submitting an optimization/scheduling paper to a journal focused on equipment design
- Confusing "uses energy storage" with "contributes to energy storage technology"

## What This Skill Does

Provides a 6-step systematic review workflow:

1. **Extract actual contributions** — Reads the full manuscript to determine what the paper *actually* does (not what the abstract claims), by examining methodology, case studies, result metrics, and reference list
2. **Classify contribution layer** — Maps each contribution to one of four layers: Device/Component, System/Operation, Planning/Optimization, or Application/Industry
3. **Build scope alignment matrix** — Cross-references each contribution against the target journal's published scope
4. **Assess modification cost** — Estimates effort to fix mismatches: Reframing (1-2 weeks), Augmenting (1-2 months), or Rebuilding (3+ months)
5. **Recommend journals** — Provides ranked alternatives with scope match reasoning, modification requirements, and risk factors
6. **Technical quality quick-check** — Flags obvious issues (conceptual errors, missing benchmarks, unjustified parameters) that cause rejection regardless of scope

## Built-in Knowledge

- Scope profiles for 15+ major power/energy journals (IEEE, Elsevier, IET, CSEE)
- Common scope trap lookup table for the most frequent mismatch patterns
- Modification cost estimation framework
- Journal recommendation template with risk assessment

### Covered Journals

| Publisher | Journals |
|---|---|
| IEEE | Trans. Power Systems, Trans. Energy Conversion, Trans. Smart Grid, Trans. Industry Applications, Trans. Power Delivery, Trans. Sustainable Energy, Trans. Power Electronics, Trans. Industrial Electronics |
| Elsevier | IJEPES, Journal of Energy Storage, Applied Energy, Electric Power Systems Research |
| Others | CSEE JPES, MPCE, IET GTD |

## Installation

Copy the `SKILL.md` file to your agent's skills directory:

```bash
# For OpenCode / Claude Code agents
cp SKILL.md ~/.agents/skills/journal-scope-review/SKILL.md

# Or clone directly
git clone https://github.com/CaoYongshengcys/journal-scope-review.git ~/.agents/skills/journal-scope-review
```

## Usage

The skill is triggered automatically when you:
- Ask the agent to review a paper before submission
- Ask which journal to submit to
- Share a rejection letter and ask for analysis
- Ask "is this paper suitable for [journal name]?"

Example prompts:
```
Review my main.tex and tell me if it's suitable for IEEE Transactions on Energy Conversion.

My paper was rejected from [journal]. Why, and where should I submit instead?

Which journal should I target for this manuscript?
```

## Origin

This skill was developed from a real-world case: a power systems paper on multi-type energy storage capacity planning for AGC frequency regulation was desk-rejected by IEEE Transactions on Energy Conversion for scope mismatch. The systematic analysis process used to diagnose the mismatch, evaluate alternative journals, and estimate modification costs for each target was then generalized into this reusable skill.

## License

MIT
