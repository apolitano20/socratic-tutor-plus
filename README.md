# Socratic Tutor Plus

A skill that turns an AI assistant into a personal tutor for any subject. It asks one question at a time, adapts to your answers, and comes back to the parts you found difficult.

> Teach me how database indexes work. I can write SQL, but I want to understand why a query planner might ignore an index.

The tutor starts by asking what you want to learn and how far you want to go. After a few diagnostic questions, it builds a map of your skills and rates each one from 0 (unfamiliar) to 5 (can teach it).

If you're new to a topic, the tutor walks you through an example. As you improve, it gives fewer hints and asks you to predict outcomes, explain your reasoning, and handle exceptions. It revisits mistakes at spaced intervals and finishes with a mixed assessment.

## How to use

### Claude

1. [Download the ZIP](https://github.com/apolitano20/socratic-tutor-plus/archive/refs/heads/main.zip) and extract it.
2. Rename the extracted folder containing `SKILL.md` to `socratic-tutor-plus`. Compress that folder into a ZIP so the file inside is `socratic-tutor-plus/SKILL.md`.
3. In [Claude](https://claude.ai/plugins), select **Plugins → Add → Upload plugin** and upload your ZIP. If your sidebar shows **Customize**, use **Customize → Skills → + → Create skill → Upload a skill** instead.
4. Start a chat and ask Claude to teach you a topic using Socratic Tutor Plus.

[Claude's guide to custom skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Claude Code

To install for your user account, run this in a terminal with Git installed (macOS, Linux, or Windows PowerShell).

```sh
git clone https://github.com/apolitano20/socratic-tutor-plus.git "$HOME/.claude/skills/socratic-tutor-plus"
```

For a single project, use `.claude/skills/socratic-tutor-plus` inside the project instead. In Claude Code, start a session with a prompt like this.

```text
/socratic-tutor-plus Teach me Bayes' theorem using medical screening examples.
```

[Claude Code skills documentation](https://code.claude.com/docs/en/skills)

### Other agents and chatbots

If your agent supports [Agent Skills](https://agentskills.io), copy the folder containing [SKILL.md](SKILL.md) into its skills directory.

For a plain chatbot, open [the raw instructions](https://raw.githubusercontent.com/apolitano20/socratic-tutor-plus/main/SKILL.md). Copy everything from the heading `# Socratic Tutor Plus` onward into a new chat, then describe what you want to learn.

## Study from your own materials

You can use your own notes, slides, PDFs or articles as the basis for a session. Attach files to the chat if your assistant supports uploads, or paste a relevant excerpt. In Claude Code, point to a file in your project. You can also share a link if the assistant can open it.

Tell the tutor which sources to use and whether it can draw on outside knowledge. For example:

> Quiz me on chapters 2 and 3 of the attached PDF. Use only those chapters. After each answer, explain what I missed and point me to the relevant section. If the text doesn't cover something, say so.

Only share materials you have permission to use with your assistant. Keep private study files out of public repositories.

## During a session

| Say | What happens |
| --- | --- |
| `show progress` | See the current skill map. |
| `harder` or `easier` | Adjust the difficulty. |
| `just tell me` | Get a direct explanation for the current question. |
| `break` or `stop` | Pause the session. |
| `save state` | Get a summary you can carry into another chat. |

With file access, the tutor saves progress in `.tutor/<topic-slug>.md` in your working directory. Return to the same directory to pick up where you left off. Keep these notes private, especially in shared projects.

Without file access, ask for `save state` before closing the chat. Start your next session with `resume from:` followed by the saved summary.

## Prior art and license

Adapted from Jane Street's [socratic-tutor](https://github.com/janestreet/agent_skills). This version adjusts guidance to your level, asks how confident you are in harder answers, and tracks misconceptions so you can test them again later.

[MIT license](LICENSE.md). This is an independent adaptation with no affiliation with Jane Street.
