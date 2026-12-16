# skill-quality-workflow

An [Agent Skill](https://agentskills.io) for designing test scenarios and coverage for changed behavior.

## Usage

Use `quality-workflow` when designing test scenarios or coverage for changed behavior. It helps choose scenario matrices for complex changes, golden or snapshot tests for stable contracts, deterministic synchronization, and verification evidence appropriate to the affected surfaces.

For changes that need independent assurance, it also covers deriving acceptance
tests from requirements and reviewing a candidate against observed evidence.

See [SKILL.md](SKILL.md) for the workflow. Mandatory verification requirements are defined by the global `quality-and-verification` rules.

## Installation

```bash
npx skills add metyatech/skill-quality-workflow --yes --global
```

## License

MIT. See [LICENSE](LICENSE).
