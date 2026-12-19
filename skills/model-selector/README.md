# Model Selector

Describe the job you are considering. The skill returns one recommendation without performing the job, changing a setting or inspecting your files.

## Try it

> Use Model Selector. Choose between Fast, Balanced and Deep for replacing a fixed string with an exact verification step.

Expected response for that option list: `Fast`.

With the custom Codex profile, the same job maps to `Astra-Light`. The weights in [the decision table](SKILL.md) are rough personal heuristics. They are not official prices, measured benchmarks or quota predictions. Adjust them to your own results.

On Claude Code and Antigravity, include the exact options you can select for the most useful answer. Without a visible list, the skill returns Fast, Balanced or Deep as a descriptive tier.

## Install this skill

```sh
npx skills add ygzmert0707/agent-skills -a codex claude-code antigravity --skill model-selector --copy -y
```

See the [installation guide](../../README.md) for single-host installation and invocation syntax.
