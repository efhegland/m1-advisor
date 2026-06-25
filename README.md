# m1-advisor
Source of truth for M1 Advisor copy 
# m1-advisor

An M1 Advisor product messaging skill for Claude. It teaches anyone to write M1 Advisor copy that is on-message, compliant, and on-voice.

This skill is an **overlay on [emilybot](#relationship-to-emilybot)**, M1's base brand voice skill. emilybot governs voice, tone, and general FINRA 2210 rules. `m1-advisor` adds the product-specific layer: the messaging house, Advisor compliance guardrails, the Taylor persona, and the approved example-question bank.

## What it does

When loaded, the skill helps you draft and review any M1 Advisor copy (launch emails, push, in-app messages, web, blog, UX microcopy, FAQs) so it:

- Leads with the right benefit pillar (Personalized, Fiduciary, Transparent) for the audience.
- Clears the Advisor compliance guardrails (banned claims, RIA-vs-Advisor spelling, the "it" pronoun, no personification).
- Speaks to the Taylor persona and pulls from the approved question bank.
- Frames the fiduciary standard and client control correctly.

## Contents

| File | Purpose |
|------|---------|
| `SKILL.md` | Entry point: how to use the skill, what it changes vs. emilybot, and the pre-flight checklist. |
| `messaging-house.md` | Topline message, the three benefit pillars, proof points, and sample-copy patterns. |
| `compliance.md` | Advisor-specific guardrails: banned claims, spelling, pronoun, fiduciary framing, control framing, disclosures. |
| `persona-and-questions.md` | The Taylor persona and the approved example-question bank by tier. |

## Installation

### Cowork / Claude desktop

Download the packaged `m1-advisor.skill` file and use **Save skill** (or Settings → Capabilities → add skill).

### Claude Code or a skills directory

Clone or copy the repo contents into your skills directory:

```
git clone <repo-url> m1-advisor
cp -r m1-advisor ~/.claude/skills/
```

The skill activates automatically when you write or review copy about M1 Advisor.

## Relationship to emilybot

`m1-advisor` does not replace emilybot; it layers on top. Load emilybot first so its base voice, formality, and FINRA rules are in play, then `m1-advisor` adds the Advisor-specific overlay. Where the two overlap, the Advisor rules take priority.

## Source of truth

The skill encodes the *M1 Advisor — Product Marketing GTM Strategy* (Confluence, space MAR). When the GTM doc and this skill disagree, the GTM doc wins. Flag any drift so the skill can be updated.

## Maintenance

- **Owner:** Emily Hegland (Sr. Copywriter, Brand)
- **Questions / updates:** Emily Hegland or `#gtm-m1advisor` in Slack
- **Open item:** the required Advisor disclosure block is a placeholder pending the shortened version from Compliance. Update `compliance.md` and bump the version when it lands.

## License

Internal M1 use only. 
