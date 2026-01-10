# Agent Skills

A collection of thinking frameworks and decision-making tools as slash commands for AI coding assistants.

## Installation

### Claude Code

```bash
# User-level (all projects)
git clone https://github.com/neurofoo/agent-skills.git
cp -r agent-skills/claude/* ~/.claude/commands/

# Or project-level (single project)
cp -r agent-skills/claude/* .claude/commands/
```

## Available Skills

### Decision & Analysis

| Skill | Commands | Description |
|-------|----------|-------------|
| **[OODA Loop](claude/ooda-loop/)** | `/ooda`, `/observe`, `/orient`, `/decide`, `/execute` | Military-origin decision loop: Observe → Orient → Decide → Execute |
| **[Pre-Mortem](claude/pre-mortem/)** | `/premortem` | Imagine failure, work backward to prevent it |
| **[WRAP](claude/wrap/)** | `/wrap`, `/widen`, `/reality-test`, `/attain-distance`, `/prepare` | Counter decision biases: Widen options, Reality-test, Attain distance, Prepare to be wrong |
| **[Cynefin](claude/cynefin/)** | `/cynefin`, `/categorize` | Categorize problems as Simple/Complicated/Complex/Chaotic |
| **[Red Team](claude/red-team/)** | `/redteam`, `/advocate` | Adversarial analysis and devil's advocate |
| **[SWOT](claude/swot/)** | `/swot` | Strengths, Weaknesses, Opportunities, Threats analysis |

### Creative & Ideation

| Skill | Commands | Description |
|-------|----------|-------------|
| **[SCAMPER](claude/scamper/)** | `/scamper`, `/substitute`, `/combine`, `/adapt`, `/modify`, `/purpose`, `/eliminate`, `/reverse` | 7 creative prompts for innovation |
| **[Six Thinking Hats](claude/six-hats/)** | `/sixhats`, `/white`, `/red`, `/black`, `/yellow`, `/green`, `/blue` | Parallel thinking from 6 perspectives |
| **[Design Thinking](claude/design-thinking/)** | `/design`, `/empathize`, `/define`, `/ideate`, `/prototype`, `/test` | Human-centered design process |

### Learning & Understanding

| Skill | Commands | Description |
|-------|----------|-------------|
| **[Feynman Technique](claude/feynman/)** | `/feynman`, `/explain`, `/simplify` | Explain simply, find gaps, refine |
| **[Socratic Method](claude/socratic/)** | `/socratic`, `/question` | Deep questioning to expose assumptions |
| **[Five Whys](claude/five-whys/)** | `/5whys` | Iterative root cause analysis |

### Prioritization

| Skill | Commands | Description |
|-------|----------|-------------|
| **[Eisenhower Matrix](claude/eisenhower/)** | `/eisenhower`, `/prioritize` | Urgent/Important 4-quadrant prioritization |
| **[RICE Scoring](claude/rice-scoring/)** | `/rice`, `/score` | Quantitative prioritization: Reach × Impact × Confidence / Effort |
| **[MoSCoW](claude/moscow/)** | `/moscow` | Must have, Should have, Could have, Won't have |

### Retrospectives & Learning

| Skill | Commands | Description |
|-------|----------|-------------|
| **[After-Action Review](claude/aar/)** | `/aar`, `/review` | What was expected? What happened? Why? What next? |
| **[Post-Mortem](claude/post-mortem/)** | `/postmortem`, `/incident` | Blameless incident analysis |
| **[Start-Stop-Continue](claude/start-stop-continue/)** | `/retro`, `/ssc` | Simple 3-column retrospective |

### Strategic

| Skill | Commands | Description |
|-------|----------|-------------|
| **[Wardley Mapping](claude/wardley-mapping/)** | `/wardley`, `/map` | Value chain + evolution strategic mapping |
| **[Jobs to Be Done](claude/jtbd/)** | `/jtbd`, `/jobs` | Understand what job customers hire products for |

## Quick Reference

| When You Need To... | Use |
|---------------------|-----|
| Make a complex decision | `/ooda`, `/wrap` |
| Find root cause | `/5whys`, `/socratic` |
| Brainstorm ideas | `/scamper`, `/sixhats`, `/ideate` |
| Evaluate risks | `/premortem`, `/redteam`, `/black` |
| Prioritize work | `/eisenhower`, `/rice`, `/moscow` |
| Learn from failure | `/aar`, `/postmortem` |
| Understand users | `/jtbd`, `/empathize` |
| Plan strategy | `/wardley`, `/swot`, `/cynefin` |
| Simplify explanation | `/feynman`, `/explain` |
| Challenge assumptions | `/advocate`, `/socratic` |
| Team retrospective | `/retro`, `/ssc` |

## Structure

Each skill follows this structure:

```
claude/
  [skill-name]/
    SKILL.md              # Metadata and overview
    commands/
      [command].md        # Slash command instructions
    references/
      examples.md         # Domain examples
      [other].md          # Additional reference material
```

## Usage Examples

```
/ooda Should I accept this job offer?
/premortem We're launching the new product next week
/5whys The deployment failed
/rice Feature A vs Feature B vs Feature C
/scamper How to improve our checkout flow
/feynman Kubernetes
/swot Our competitive position
```

## Contributing

Skills follow the established pattern. See any existing skill as a template:
- `SKILL.md` has YAML frontmatter with `name` and `description`
- Command files end with `$ARGUMENTS` placeholder
- Examples show real-world application across domains

## License

MIT
