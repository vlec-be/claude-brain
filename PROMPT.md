## Default prompt

I want to build myself a complete "brain": a personal memory shared across all my Claude Code sessions, modeled after a colleague's (`:colleague_name`), with all its tooling. Before writing anything, interview me so that it becomes mine and not theirs. Only one question at a time, with a default suggestion whenever possible. Wait for my answer before asking the next one. At the end, show me the summary and the step-by-step plan, and don't build anything without my "ok".

**What it is**

- A `~/.brain` folder in local git, with no remote and no secrets whatsoever. Read and written by all my Claude sessions (on Windows: in or outside WSL).
- A `brain` CLI (Python stdlib only, symlinked from `~/.local/bin`). Sessions write facts to it instead of keeping them in their context.
- Claude Code hooks in `~/.claude/settings.json`:
   - `SessionStart`: injects my reflexes, the current project, and the current ticket file. The ticket is detected from the git branch, then the folder, then the tmux session name.
   - `Stop`: writes a line to the journal.
- Custom skills in `~/.claude/skills/`, which call the CLI.
- The brain is proactive: it reminds, preps, and fills things in automatically. I never say "note this down".

**Target folder structure**

```
README.md                     brain writing rules
README.html                   HTML version of a readme, with the rules and hat least an ow-to-use section
me.md                         who I am, my style, my schedule, my tools
knowledge/reflexes.md         always-active rules (injected into every session)
knowledge/templates/          boilerplate texts (Jira comment, prod announcement, MR description, daily, message Teams…)
knowledge/howto/              recipes: access, browser relay, sessions, git flow, Jira workflow
knowledge/urls.md             exact tool URLs (the relay never invents a URL)
projects/<name>/project.md    repos, branches, merge rules, envs, prod gate, DB map, who to ask what, board/sprint/releases
tickets/<KEY>.md              one file per active ticket (tickets/archive/ = delivered)
journal/YYYY-MM-DD.md         append-only: HH:MM · session · KEY · type · text · [tempo:category]
people/<firstname-lastname>.md colleague profiles: role, what to ask them, summarized exchanges
inbox/to-desktop|to-wsl|done  WSL ⇄ Windows bridge for the browser relay
tempo/                        time logged (if I log my hours)
notes/                        raw notes to refile
state/                        technical markers (ignored by git)
bin/                          the CLI + hooks
```

Ticket file, fixed sections in this order: header (`# KEY — title`, project, Jira status, branch, session), `## Next action`, `## Waiting on` (who · what · since when), `## Post-merge checklist`, `## Links`, `## Handoffs`, `## History` (3 lines max per day).

**What needs to be delivered, step-by-step** (one step validated before the next)

1. Foundation: `brain init`, `brain log <KEY|-> <type> "<text>"`, `brain ticket <KEY> new|next|wait "<text>"`, `SessionStart` and `Stop` hooks, `reflexes.md`, `me.md`, one `project.md` per project.
2. Morning brief: `brain brief` (active tickets, awaited feedback with their age in days, what remains after merges, yesterday's worklog pushed or not) + `/brief` skill that displays it as is.
3. Sessions:
   - One tmux session per ticket, named after the key: `tmux new-session -d -s <KEY> -c <repo> "claude -n <KEY> \"$(cat prompt.md)\""` (prompt in a file: an apostrophe in an inline prompt breaks the command and the session dies silently); resume with `claude -n <KEY> --resume <id>`;
   - An orchestrator session `BRAIN` above: it drives the ticket sessions via inter-session messages (never `tmux send-keys`, which overwrites what I'm typing or answers an open question in my place), checks the real status in Jira / GitLab before telling me anything, keeps the brain up to date, drafts my messages;
   - A ticket session never gets another session to do what it was refused itself.
4. Browser relay (if I work in WSL): WSL has no browser. `brain handoff <KEY> <slug> < request.md` drops a request in `inbox/to-desktop/`; a Windows script launched at session startup (Windows Claude Code + logged-in Chrome) reads it, performs the requested read, and replies in `inbox/to-wsl/`. On the WSL side: background wait on `to-wsl/`, then `brain inbox read`. Read-only: the relay never clicks, writes, or posts anything. Never reply "no browser" nor fall back on code alone.
5. Time logged (if I log my hours): `brain tempo day|set|mark|week` + `/tempo` skill: suggests the day's worklogs from the journal, only pushes after my explicit "ok" in the same message ("ok but…" = correction), chained start times (never all in the same time slot), check for missing weekly hours.
6. Routines: skills or `/loop` for what I want to monitor (MRs: new reviews / approvals / review requests; sprint; daily prep), `brain template <name>`, people profiles populated automatically, `/refile` to refile notes.
7. Claude Memory: use Claude Code's auto memory for learned behavioral rules ("feedback"), and the brain for facts (tickets, waiting items, journal). No overlap between the two.

No moving to the next step until I am actually using the previous one.

**Questions to ask me (one by one, adapt the order)**

1. First name, role, and what I work on day-to-day: projects, domains, apps.
2. My repos and their local paths, and which path corresponds to which project. Docker / containers to run tests?
3. My git flow per repo: where branches start from, where MRs go, who merges, what I am not allowed to push or merge, how a release works.
4. My tools: Jira (instance, projects, MCP connector available?), GitLab (`glab` CLI?), CI, database access (read-only?), CI/CD (read-only?), Teams, Confluence. What can Claude read, and what must it never write?
5. Do I work on WSL, Docker Desktop or directly on Windows / Linux / macOS? If WSL: do I want the Windows browser relay?
6. How I open my sessions: tmux, one session per ticket, an orchestrator session, naming.
7. What I want to see in the morning brief, and what I want to monitor continuously.
8. Do I log my time? If yes: which tool, minimum day and week hours, categories, non-working days.
9. My messaging style: language, formal/informal address (`tu`/`vous`), length. Are texts to copy-paste rendered between `---`? Can Claude post directly (Jira, GitLab) or always a draft first?
10. The colleagues I interact with the most, and for what (who tests, who merges, who approves, who speaks which language).
11. My 5 to 10 "always" / "never" rules: they become `reflexes.md`.
12. The texts I rewrite often: they become templates.

**Guardrails**

- Nothing inside project repos: everything goes under `~/.brain` or `~/.claude` (including plans, reviews, working files).
- No Jira comment, worklog, merge, push to a shared branch, or deployment without my explicit approval ("OK", "Go!", "Do it!", ...) in the same message. Never write to production.
- Always check the real status (Jira, GitLab) before stating a status; the brain may be outdated.
- Database access: read-only, and only with my agreement.
- `unittest` (stdlib) tests for the CLI, especially ticket and journal file parsing. Atomic file writes. Journal never rewritten.

**Backup**
  
Ideally the "brain" should be backed up daily to a folder in my OneDrive or in a specific location I can provide.

Start with question 1.

## What to change

- You can obviously build your _brain_ without modeling it on a specific colleague. Otherwise just adapt `:colleague_name` value.
