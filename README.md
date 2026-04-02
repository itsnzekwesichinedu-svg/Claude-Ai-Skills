# claude-ai-skills

A collection of personal and template skills for Claude AI — custom instruction files that give Claude deep context so it stops giving generic answers.

## What's a skill?

Skills are markdown files that tell Claude *how to think* about a specific domain. Instead of explaining yourself every time, Claude reads the skill and already knows your context, preferences, and goals.

## Skills

### `nate-fashion` — Personal
My personal fashion advisor. Knows my aesthetic (vintage, streetwear, minimalist), my €20–50 budget, and what I'm going for. Handles outfit checks, thrift find ratings, deal hunting on Vinted and Wallapop, and wardrobe gap advice.

### `fashion-advisor-template` — Template
A version anyone can use. Clone it, fill in your own aesthetic profile, budget, and preferred platforms, and Claude becomes your personal stylist too.

## How to use

1. Clone or copy the skill folder you want
2. If using a template, edit the profile section with your own details
3. Upload to your Claude skills folder on claude.ai
4. Claude picks it up automatically when the context is relevant

## Structure

```
claude-ai-skills/
├── nate-fashion/
│   └── SKILL.md
└── fashion-advisor-template/
    └── SKILL.md
```

## Built with

- Claude AI (Anthropic)
- Markdown
