---
name: new-thread
description: Move the current job into a brand-new standalone chat to save usage, without losing context. Use when the user says "new thread", "start a new thread", "create a new thread", "new chat", "start fresh in a new chat", or types /new-thread.
---

# New thread

The user wants **one separate, top-level chat** that carries on this job. Not a side chat, sub chat, fork or subagent
nested under this one. Long chats cost more because every reply re-reads the whole conversation. A new thread only
reads a short handoff file.

Anything typed after `/new-thread` is what the new thread should do. With nothing typed, it continues the current job.

## 1. Write the handoff file

Write or update `START-HERE.md` in the job's own folder (the project root if it has none). If that file exists and is
about something else, use `START-HERE-<job>.md`. Under 80 lines, replacing anything out of date:

- **The job:** what is wanted and what done looks like, in the user's own words.
- **State:** what is finished, what is running right now (ids, how to check it), what is next. Link the files.
- **Decisions that stand:** approvals and corrections, newest wins, quoted.
- **Tried and rejected:** and why, so nobody tries it again.
- **How to do it:** exact commands, settings and values that worked, and known traps.
- **Limits:** what still needs the user's yes, budgets, things never to do.
- **Not done, not checked:** say so plainly.

Never put passwords, keys or tokens in it. Read this chat once more from the top and check that each of the user's
messages is covered. Check that every linked file exists.

## 2. Start the thread

Use the first option this app has:

1. **A tool that starts a session** (Claude desktop app: `start_session`). Start it "fresh", never as a fork, in the
   same folder, with a brief that says: read START-HERE.md first, then carry on. Then move it to top level with
   `detach_session`, so it does not sit under this chat or report back to it. Give the user its link.
2. **No such tool** (terminal, IDE, web, other assistants). Tell the user to open a new chat in the same folder and
   paste this, filled in, in a code block:
   `Read <path>/START-HERE.md first, then carry on with the job it describes.`

**On a phone (Remote Control).** The app refuses to start a session when the user is on Remote Control and this chat was
itself started or forked from another chat. No skill can switch that off, so do not look for a way around it:
1. Try once. If refused, do not retry in the same turn. Say why in one line.
2. Give one paste line per job, most urgent first, each in its own code block. Say the new chats have not started.
3. When the user writes again, try once more, since they may be back at the computer. First list the open sessions, so a
   chat they already opened by hand is not doubled. If it works, tell them not to use the old paste lines.
4. Suggest a "Home base" chat: one they open by hand on the computer and leave there. The app allows starting threads
   from a chat the user opened, also from the phone.

If moving it to top level fails, say so and tell the user how: right-click the new chat and detach it.

## 3. Let go here

Stop working on that job in this chat, so two chats never edit the same files. Leave jobs that are already running
alone and list them in the handoff file. Reply with only the link (or the line to paste), what was saved, and
anything you were unsure about.
