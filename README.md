# C4C Skill Examples

Five real Claude Code skills I actually use. Read them. Get a feel for the pattern. Then write your own.

---

## Add this to your CLAUDE.md

Drop this line into your global CLAUDE.md (the one at `~/.claude/CLAUDE.md`):

```
If you feel like something I'm doing could be a skill, let me know.
Don't write it yet. Just flag it. Here are good examples to look at:
https://github.com/alexdobrenko/c4c-skill-examples
```

That single line turns Claude into a skill scout. Anytime you do something twice, anytime there's a workflow that could be captured, Claude flags it. You keep doing your thing, the skill ideas come to you.

---

## The five examples

### 1. spar — opinionated, narrow

Two voices argue both sides of a decision you're stuck on. Doesn't pick a winner. Helps you see the shape of the choice.

https://github.com/alexdobrenko/spar

What to notice: the description fires on words like "stuck", "torn", "can't decide". The whole skill has one job and the description names it.

### 2. starter-chief-of-staff — self-updating

A Chief of Staff that interviews you once, rewrites itself into a personalized version, and keeps tuning from every check-in.

https://github.com/alexdobrenko/starter-chief-of-staff

What to notice: read SKILL.md once before you run it, then again after the interview. The file rewrote itself. A skill that builds a skill.

### 3. starter-voice — learning by example

Learns your writing voice from samples you give it, then keeps tuning based on how you edit its drafts.

https://github.com/alexdobrenko/starter-voice

What to notice: voice can't be described in adjectives. The skill ingests your real writing as the source of truth. Show, don't tell.

### 4. end-session-skill — the teaching loop

Wraps up your session. Logs what you did, captures any corrections you made, drops them into rule files so the same mistake doesn't get made next time.

https://github.com/alexdobrenko/end-session-skill

What to notice: this is the loop. The skill pulls signal out of the session and writes it back into the files Claude reads next time. That's how a setup gets sharper over time.

### 5. lookhere-skill — utility

Takes structured JSON and turns it into an interactive HTML page you can open in your browser. Tiny job, sharp scope.

https://github.com/alexdobrenko/lookhere-skill

What to notice: not every skill is a workflow or a personality. Some are one-trick utilities you call by name. The description tells Claude exactly when to reach for it.

---

## For building sites (C3 Week 3)

Four skills that compose into a website-shipping workflow:

[for-building-sites/](for-building-sites/) — `/one-pager`, `/deploy`, `/look-mom`, `/wrap`. Pick one. Build it. Use it. The skill is the compound move.

---

## What makes a good skill

- **One job.** Named clearly in the description so Claude knows when to fire it.
- **Written in English.** No code required. The SKILL.md file is the whole thing.
- **Built from a real annoying repeated thing you do.** Not a generic helper.
- **Updated every time you correct it.** First version is allowed to be ugly. Just ship it.

That's the whole pattern.

---

## How to use this list

1. Pick the example closest to something you'd want to build.
2. Open its SKILL.md file in the repo.
3. Read it twice. Once for what it does, once for how it's written.
4. Copy the structure. Replace the contents with your version.
5. Save as `~/.claude/skills/your-skill-name/SKILL.md`.
6. Restart Claude. Use it. Improve it.

Made for Code for Creatives. Reach me if you build something good.
