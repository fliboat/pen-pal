# Pen Pal (笔友)

[中文](README.md) | English

A Doubao (豆包) skill for recruiting and screening **human** pen pals. Applicants do not write a self-statement: their own Doubao AI evaluates them against five criteria using its long-term memory of them (optionally combined with a public social account they voluntarily provide and that is confirmed to be theirs). Only approved applicants may leave an email, be recorded in the Feishu Base, and view the list of approved pen pals.

The screening is a mutual check-in before participating: both sides treat themselves and each other as people who take responsibility, act under uncertainty, and show up in a relationship. It is not a personality test or an objective assessment.

## Five criteria (0–2 each, 10 total)

1. **Ownership, not evasion** — acknowledges both external constraints and the choices still available.
2. **Acts under uncertainty** — keeps trying, testing, and revising even when outcomes are not guaranteed.
3. **Neither romanticizes nor exaggerates suffering** — distinguishes necessary cost from pointless friction.
4. **Grows in relationships** — willing to do things together, carry friction, and contribute.
5. **Knows what they want** — separates real needs from desires fed by the environment or algorithms.

**Vetoes:** blaming everything on external forces with zero personal responsibility; treating "I've seen it all" as an excuse to withdraw while disparaging those who act; asking for emotional company without offering anything in return; dodging concrete questions with slogans or labels. A veto requires concrete evidence.

**Verdict:** **Approved** ≥ 8 with no veto; **Hold** 5–7 or insufficient evidence (may re-check once after supplying more evidence); **Rejected** ≤ 4 or any veto. Only approved applicants are recorded.

## Files

- `SKILL.md` — main skill definition
- `references/reviewer-rules.md` — rules to forward to the applicant's own Doubao AI
- `references/criteria.md` — scoring rubric and veto rules
- `references/pen-pal-base.md` — Feishu form and read-only list links, coordinates, fields, and `lark-cli` sync commands

## Install and data

Place this repo in Doubao's user-skills directory:

```
~/.doubao/agent_mode/workspace/.user_skills/pen-pal/
```

(or `skills/pen-pal/` in a plugin project).

Data is split into two Feishu tables so nobody needs edit permission (links and coordinates in `references/pen-pal-base.md`):

- **Application form** (public, append-only): anyone can submit a nickname, verdict, score, reason, and email (all required), plus an optional note. Submitters cannot view or change existing records. Registration time is generated automatically.
- **Approved list** (separate read-only table, readable by organization members with the link): nickname, email, note, and join time. The maintainer uses `lark-cli` to sync approved entries from the application records, deduplicating by nickname and email first.

Self-statements, observation notes, and memory excerpts are neither collected nor stored by the recruiter. Approved applicants' emails appear in the read-only list for other approved applicants; this is disclosed before they submit.

**Language note:** the skill itself, the review rules, and the Feishu field names are in Chinese, and the workflow depends on Doubao, Feishu, and `lark-cli` on the maintainer side. This English page is a summary for visitors, not a localized runnable version.
