# Questions panel for Claude Code

English | [Русский](README.ru.md)

This is the side-pane edition of [claude-questions-pane](https://github.com/jabenb/claude-questions-pane): the same mod, with the questions in a pane of Claude itself instead of a browser page on the webhub hub. It needs no other mod. Its plugin is named `questions-panel`, so both can be installed side by side.

When Claude has several things for you to decide (open points of a feature, implementation choices, clarifications), it usually writes them as a numbered list. You then answer "1 — yes, 3 — later" and lose track of which answer goes with which question, and of what Claude said back.

This mod moves those questions into a side pane. Claude posts them there, you answer each one in its own field or with a ready option, and the pane sends all answers back as one message, each under its question. Claude then replies to every answer, and its reply shows under that question, marked as resolved or still open.

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install questions-panel --marketplace Jabenb/questions
```

Answer `y` to add the marketplace, then pick a scope (see below).

From a shell:

```bash
claude plugin install questions-panel --marketplace Jabenb/questions
```

In the Claude desktop app: click **+** next to the prompt box, then **Plugins**, **Add marketplace** with `Jabenb/questions`, then **Add plugin**.

### Globally or for one project

The scope decides where the mod runs:

| Scope | Runs in | Written to |
|---|---|---|
| `user` (default) | every project | `~/.claude/settings.json` |
| `project` | this repository, for everyone who clones it | `<project>/.claude/settings.json`, committed |
| `local` | this repository, only for you | `<project>/.claude/settings.local.json`, not committed |

Globally:

```bash
claude plugin install questions-panel --marketplace Jabenb/questions --scope user
```

For one project (run it in the project's folder):

```bash
claude plugin install questions-panel --marketplace Jabenb/questions --scope project
```

If you already load the mod from a folder (`--plugin-dir` or `CLAUDE_CODE_PLUGIN_DIRS`), remove that first: otherwise it loads twice.

## Language

The pane and the answers message are in Russian by default. The install asks for the `language` option (`en` or `ru`); change it later in `/config` or under `/plugin`.

## Use

- Ask Claude for its questions, e.g. "look at this feature and prepare your questions". Claude calls the pane's `ask` tool instead of writing a list, and the pane opens.
- Open the pane any time with `/questions` or the ❓ button in the footer.
- Each question has its own field; ready options are buttons (press again to clear). What you type is saved when you leave the field.
- **Send** sends one batch, **Send all answers** sends every answered question. Each answer is quoted under its question with an id like `[2.1]`.
- Claude answers each id with the `reply` tool: ✓ resolved, or open again when it asks you something back. A follow-up brings its own ready options, in place of the question's old buttons. **↺ reopen** and **✓ resolved** let you change that by hand.
- **⧉** next to a batch copies the whole batch, next to a question copies that question: its text, the whole exchange under it, the options still offered and an unsent draft.
- **Hide** removes a batch from the pane, **Clear resolved** removes batches where everything is resolved. Neither touches the chat.

## Interview skills

Skills like `/grill-me` and `/grill-with-docs` from [mattpocock/skills](https://github.com/mattpocock/skills) (and the `grilling` skill Claude calls by itself) interview you one question at a time until every decision of a plan is made. With this mod they keep that method but ask in rounds in the pane:

- A round holds only questions that do not depend on each other; the next round is built from your answers, so you are never asked about a branch you already ruled out.
- Every round goes to the pane, even one with a single question, so the whole interview stays in one place.
- Claude looks in the code first and does not ask what it answers.
- Each question carries Claude's recommended answer as its first option, marked "(recommended)": press it to accept.
- Batches are titled `<topic> — round N`, so the pane shows how far the interview has got.
- When no decision is left open, Claude writes the final brief, every decision with its reason, where your project's instructions keep such documents (in chat when they say nothing), and starts the work only once you confirm it.

Install the skills next to this mod, in the same project:

```bash
claude plugin install mattpocock-skills@claude-plugins-official --scope local
```

then start a new session and run e.g. `/grill-with-docs add a CSV export of orders`.

## How it keeps the questions

Each session has its own file, `~/.claude/mods-data/questions-panel/<session id>.jsonl` (under `$CLAUDE_CONFIG_DIR` when that is set): one line per change, so a restart or `--resume` brings the pane back as you left it, drafts, folded and hidden batches and statuses set by hand included. A file that grows long is rewritten as one snapshot.

- **Fork.** Every row the pane leaves in the chat (Claude's `ask` and `reply` results, the answers message) ends with a short marker like `‹q:1a2b3c4d#7›`: whose file, and how far it had got. A fork finds the last marker in the history it copied and starts from the parent's file at that point, so it does not pick up what the parent did after the fork.
- **Older sessions.** A session with no file yet (from before this version, or whose file is gone) is rebuilt from the chat history on its next start and gets its file then. Drafts, folds, hidden batches and statuses set by hand were never written down for those, so they are not brought back.
- **Clean-up.** Once a day the mod deletes the files of sessions whose chat Claude Code has already removed (it keeps chats for `cleanupPeriodDays`, 30 days by default) and that were not touched for 30 days.

## Uninstall

```
/plugin uninstall questions-panel
```

## License

MIT
