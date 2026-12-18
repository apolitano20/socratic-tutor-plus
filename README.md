# Socratic Tutor Plus

A Claude skill for practising a subject one question at a time. I used it while preparing for the IAPP Artificial Intelligence Governance Professional (AIGP) exam to find gaps in my understanding and revisit difficult topics.

Adapted from Jane Street’s [socratic-tutor](https://github.com/janestreet/agent_skills). This independent adaptation has no affiliation with Jane Street or the IAPP.

## Try it

For Claude Code, copy the folder containing SKILL.md and LICENSE.md into `~/.claude/skills/socratic-tutor-plus/`. For a chat session, paste the instructions below the front matter in SKILL.md. Then ask something like this.

> Quiz me on human oversight in AI governance. Start with a short diagnostic, then give me a scenario and ask me to explain my reasoning. Revisit anything I struggle with.

The tutor guides you through examples, adjusts the level of support, and revisits topics over time. Try **show progress**, **harder**, **easier**, or **save state**.

## Study notes and privacy

With file access, the tutor can write progress notes to `.tutor/` in your working directory. Keep those notes private. Without file access, use **save state** and paste the summary into a later session.

This repository contains tutoring instructions only. It includes no exam questions or course materials. Check generated answers against authoritative sources and use only materials you have permission to share.

## License

[MIT](LICENSE.md). The original Jane Street copyright and permission notice are included.
