# OSCAR-Research

A structured research skill for AI agents (Claude Code, OpenClaw, Hermes Agent, etc.) that enforces the **OSCAR systematic research model** for competitive intelligence, market research, and product analysis.

## What is OSCAR?

OSCAR is a 5-step research methodology that prevents sloppy, unfocused research by enforcing strict sequential progression:

| Step | Name | Purpose |
|------|------|---------|
| **O** | Objective | Lock the business decision before researching |
| **S** | Scope | Define dimensions and metrics to investigate |
| **C** | Checklist | List specific research targets (keep it lean) |
| **A** | Acquisition | Gather information systematically |
| **R** | Reasoning | Cross-compare, conclude, and answer the original Objective |

Each step depends on the previous one. No skipping.

## Key Design Principles

- **O determines SC** -- Every dimension and target must trace back to the Objective
- **S determines C** -- Every research target must map to defined dimensions
- **SC guides A** -- Every data collection action must serve a specific dimension x target
- **A completeness determines R** -- Flag gaps before concluding
- **R looks back at O** -- Final output must explicitly answer the original decision criteria

## Installation

### Claude Code

```bash
cp SKILL.md ~/.claude/skills/oscar-research/SKILL.md
```

### Hermes Agent / OpenClaw (agentskills.io compatible)

```bash
mkdir -p ~/.hermes/skills/oscar-research/
cp SKILL.md ~/.hermes/skills/oscar-research/SKILL.md
```

Or for OpenClaw:

```bash
mkdir -p ~/.openclaw/workspace/skills/oscar-research/
cp SKILL.md ~/.openclaw/workspace/skills/oscar-research/SKILL.md
```

## Usage

Trigger the skill by saying any of:

- "帮我调研 [topic]"
- "竞品分析 [product]"
- "市场调研 [market]"
- "OSCAR research [topic]"
- "competitive analysis [product]"

The agent will walk you through O -> S -> C -> A -> R, asking for confirmation at key checkpoints.

## Example Output Structure

```
## 1. Objective
- Business decision + success criteria

## 2. Scope
- Dimensions table with metrics and rationale

## 3. Checklist
- Must-research targets + optional targets

## 4. Acquisition
- Data collection plan + structured findings + information gaps

## 5. Reasoning
- Cross-comparison + decision recommendation + uncertainty flags
```

## License

MIT
