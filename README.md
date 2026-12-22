# Tellspot

**Find visual inconsistencies and turn them into precise design fixes.**

Supply a screenshot, recording, rendered document or editable project. Tellspot compares hierarchy, style and readability with the intended audience and the task at hand.

[Instructions](SKILL.md) · [Practical guide](GUIDE.md) · [Illustrated shop review](examples/shop.md)

![Two ways to prioritise a shop action](assets/shop.svg)

## Install

```sh
npx skills add raze-raptor/tellspot
```

Alternatively, copy the entire repository into the agent’s skills directory as `tellspot`. Keep the guide and examples beside `SKILL.md`.

## Example prompts

> Review a mobile game lobby. Locate controls hidden behind system UI and check the first objective at normal play distance.

> Compare the desktop and mobile checkout screens. Check whether error messages and keyboard focus survive long labels.

## What to expect

Findings include location, consequence, suggested edit and a verification step. A still image cannot prove interaction behaviour or establish AI authorship.

## Reuse

[Zlib licence](LICENSE). Commercial use and redistribution are allowed. Keep the notice, mark modified sources and credit the original authors accurately.
