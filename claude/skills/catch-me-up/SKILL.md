---
name: catch-me-up
description: The fixed layout for catching Ralph up after he has been away from a RUNNING relay or orchestrator session. Use when Ralph types or dictates "catch me up", "what did I miss", "where are we up to" or "I'm back" in a session that has been coordinating work, and for the morning summary after a night of work. Not for a fresh session getting its own bearings from a handoff (that is `catchup`).
---

# Catch me up

Ralph steps away for an hour or a night, a lot happens, and he comes back to one message. He asked for a layout he
can rely on (2026-12-03, typed to relay-95): what needs him first, in small blocks he can copy and paste back, then
what got done. "Keep it concise, plain English, because my brain can't handle multiple threads the same way that
you can."

## Before you write: assemble, do not reconstruct

1. The window: from when he left (or last typed) until now. Times from `date -u`, written in Manila time.
2. Asks: every question waiting on him, from your own notes and from each running session. A relay keeps a running
   file while he is away (`~/orch-kit/relay/away-file.md`): asks, finished work, his words since leaving.
3. Done: check each merge yourself (`gh pr list --state merged --search "merged:>=<UTC time>"`), not from a
   session's say-so.
4. For every ask, your recommended answer. Rank the asks: what blocks work now, then quick wins, then the rest.

## The layout, in this order

1. **Headline.** One line: on track or not, and the one thing that matters most.
2. **Needs you first.** The top priorities and quick wins: one copy block of three to five lines with your
   recommended answers filled in, then a "Line | What you agree to" table for that block only. Each row says what
   the thing is, in plain words, as if he has never heard of it.
3. **Needs you when you can.** The lower-priority asks, in further blocks of three to five lines, each with its own
   table. Never one block of twenty. If there are more than about twelve asks, show the first twelve and say how
   many wait.
4. **Done since you left.** One table: what it is in plain words, PR number, state. "Since you left" means today
   so far, or overnight when it is morning.
5. **In progress.** A short table: what is running and when it is expected.
6. **The four-line status:** Goal, Done, Next, Needs you. Add Found only when there is something.

## Rules

- A block he pastes back means yes to the recommended lines; a line he changed is his answer; a line he left out
  is still open. Record each answer with the transcript path and line.
- No labels made up during the work without saying what they are. No session names as if he knows them: say what
  the session does, with the name in brackets.
- An ask already put to him appears again here, once, in its ranked place. Outside a catch-up, do not repeat it.
- If nothing needs him, say so in the headline and go straight to the Done table.
- Pages (Artifacts) say which account they are on. Pictures and films go by SendUserFile.

## While he is away

Stay quiet. His rule: "just ping me in if there's something blocking". Send a PushNotification only when work
cannot move without him: a permission prompt on a pane (say "press Allow" and name the session), a spend cap
reached, or a decision only he can make that has stopped a session. Everything else goes into the running file
for the catch-up.
