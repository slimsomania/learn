# Claude Code skills: authoring notes

Related: [ROADMAP.md Phase A](../ROADMAP.md) (one useful skill, with its loading checked) and the **Skill** term in [section-2-core-concepts.md](section-2-core-concepts.md).

## A good skill answers two questions

From a video on skills (source: _add link_):

1. **When should it be invoked?** The trigger: which requests, situations or phrases should make the agent reach for it.
2. **What should it do?** The procedure: the steps, the inputs it needs, the output it produces and when it's done.

**Why this split matters:** until a skill is used, only its `description` sits in context. The agent decides whether to load the skill from that line alone. So:

- The **"when"** must be in the `description` frontmatter. If it's only in the body, the agent never sees it and the skill doesn't fire (or fires at the wrong time).
- The **"what"** goes in the `SKILL.md` body (plus any scripts). It loads only after the skill is picked, so it can be detailed.

## Example from this repo

`.claude/skills/research-topic` description:

> Add a new topic to ROADMAP.md, or refresh an existing one, through an independent research → validate → integrate loop. Use when the learner asks "what should I learn for X", "add X to the roadmap", or "is X still worth it".

- First sentence = what it does.
- "Use when …" with the actual phrases a user would type = when to invoke it.

## Checklist when writing a skill

- [ ] `description` says what it does in one sentence.
- [ ] `description` has a "Use when …" clause with concrete triggers (real phrases, file types, situations).
- [ ] Body lists steps, inputs, output and a clear done condition.
- [ ] Test it: ask for the task in natural words without naming the skill and check it actually loads.
