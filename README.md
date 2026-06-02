# order-coffee

A Claude Code skill for ordering coffee agentically from [Tiny Waffle Coffee](https://tinywaffle.co).

## What it does

Provides the `order-coffee` skill, which lets Claude place coffee orders from Tiny Waffle Coffee on your behalf. The skill follows the merchant's agent guidance at [tinywaffle.co/agents.txt](https://tinywaffle.co/agents.txt).

## Installation

Install as a personal Claude Code skill by copying it into your skills directory:

```bash
git clone https://github.com/lamroger/order-coffee.git
mkdir -p ~/.claude/skills/order-coffee
cp order-coffee/SKILL.md ~/.claude/skills/order-coffee/
```

Restart Claude Code (or start a new session) and the `order-coffee` skill will be available. Confirm it loaded by running `/help` or typing `/order-coffee`.

## Usage

Ask Claude to order coffee, for example:

> order me a bag of coffee

Claude will invoke the `order-coffee` skill and walk through the order.

## Files

- `SKILL.md` — the skill definition.
