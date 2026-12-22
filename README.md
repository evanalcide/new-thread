# /new-thread

A Claude Code skill. Say "new thread" or type `/new-thread` and Claude moves the job you are on into a fresh,
standalone chat, so you stop paying for a long one.

1. It writes a short `START-HERE.md` with the job, what is done, your decisions, what was rejected and what is next.
2. It starts a separate top-level chat that reads that file and carries on. In the Claude desktop app it does this
   itself. Elsewhere it gives you one line to paste into a new chat.
3. It stops working on the job in the old chat, so two chats never edit the same files.

Type what you want after it: `/new-thread finish the login page`.

## Install

Copy the folder `skills/new-thread` into `~/.claude/skills/`, for every project, or into `.claude/skills/` inside one
project. Then open a new chat and type `/new-thread`.

Mac or Linux:

```bash
git clone https://github.com/evanalcide/new-thread.git new-thread-skill
mkdir -p ~/.claude/skills && cp -r new-thread-skill/skills/new-thread ~/.claude/skills/
```

Windows PowerShell:

```powershell
git clone https://github.com/evanalcide/new-thread.git new-thread-skill
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse new-thread-skill\skills\new-thread "$HOME\.claude\skills\"
```

MIT license.
