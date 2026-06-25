---
name: m1-advisor
description: M1 Advisor product messaging skill. Use whenever writing, drafting, editing, or reviewing copy that mentions, promotes, or explains M1 Advisor (M1's AI financial advisor), including launch emails, push, in-app messages, web pages, blog posts, UX microcopy, FAQs, or any communication where M1 Advisor is the subject. Pairs with and layers on top of emilybot (base M1 voice). Trigger any time the copy is about M1 Advisor, an "AI advisor," the RIA/fiduciary angle, or the Tranche 1/GA launch. If emilybot is the base voice, this skill is the Advisor overlay.
---

# m1-advisor — M1 Advisor Messaging Overlay

This skill teaches anyone to write M1 Advisor copy that's on-message, compliant, and on-voice. It is an **overlay on emilybot**. It does not replace M1's base brand voice; it adds the product-specific layer for M1 Advisor.

M1 Advisor is an AI financial advisor built natively into M1. It operates as a Registered Investment Adviser (RIA), held to the fiduciary standard, gives advice personalized to the client's real M1 data, and shows its reasoning. Launching Q3 2026 to existing M1 clients (Tranche 1: clients with an advisor, late July/August; GA: rest of base, week of 9/8).

---

## How to use this skill

**Step 1: Load emilybot first.** This skill assumes emilybot's voice, tone, and FINRA rules are already in play. If you haven't loaded emilybot, do that first. Base voice, formality (4/10), biggest-gun-first, sentence case, benefit-over-feature, and general FINRA 2210 rules all live there and still apply.

**Step 2: Load this skill's three files.**

- `messaging-house.md`: the topline message, three benefit pillars, proof points, and sample-copy patterns. Read before writing any Advisor copy.
- `compliance.md`: Advisor-specific guardrails that go *beyond* emilybot: banned claims, spelling rules, the "it" pronoun, fiduciary framing, control framing, and disclosures.
- `persona-and-questions.md`: the Taylor persona and the approved example-question bank to pull from.

**Step 3: Write, then run the checklist below.**

---

## What this overlay changes vs. base emilybot

emilybot still governs everything. These are the Advisor-specific additions that take priority when there's overlap:

- **Subject is always "M1 Advisor."** Never "M1 Intelligence" (old beta name), never just "Advisor" on first reference, never "the AI."
- **Pronoun is "it."** Never he/she/they. M1 Advisor is a tool, not a person.
- **Spelling trap:** RIA = Registered Investment Advis**er** (with an *e*). The product = M1 Advis**or** (with an *o*). Never mix these.
- **Lead with the three pillars:** Personalized, Fiduciary, Transparent. Pick the strongest for the format; don't dilute across all three in short copy.
- **Capability → benefit, always.** Not "it remembers your goals" but "every conversation builds on the last." See emilybot's benefit-over-feature rule, applied to Advisor features.
- **Control is a feature, not a caveat.** "The final call is yours" is part of the pitch, not fine print.
- **Avoid em-dashes wherever possible.** Recast with a period, comma, or colon instead. The occasional em-dash is fine, but don't lean on them. They read as an AI tell and clutter the rhythm.
- **Example questions must be specific and inspiring.** Pull from `persona-and-questions.md`; don't invent generic ones.

---

## Quick reference: Advisor non-negotiables

Before submitting any M1 Advisor copy, confirm:

- [ ] Calls it "M1 Advisor" (not M1 Intelligence, not "the AI")
- [ ] Uses pronoun "it" throughout; no "I," no personifying it as a person
- [ ] RIA spelled "Adviser" / product spelled "Advisor," not mixed
- [ ] No banned claims (see `compliance.md`): not "better than a human advisor," not "no conflicts in the model"
- [ ] Fiduciary framed as a *legal* standard ("the same legal duty a human advisor owes you"), not a vibe
- [ ] Every capability tied to a client benefit
- [ ] Em-dashes minimized (recast with periods, commas, or colons where possible)
- [ ] "You're in control / the final call is yours" present where relevant
- [ ] Example questions are specific and pulled from the approved bank
- [ ] Required disclosures included (see `compliance.md`)
- [ ] Passes all emilybot non-negotiables too (biggest gun first, sentence case, clear next step)

---

## About this skill

Built to pair with emilybot for the M1 Advisor Q3 launch. Source of truth: *M1 Advisor, Product Marketing GTM Strategy* (Confluence, space MAR). When the GTM doc and this skill disagree, the GTM doc wins; flag it to Emily for an update. Questions: Emily Hegland or `#gtm-m1advisor` in Slack.
