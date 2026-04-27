# Skills for Building Sites

Four skills that compose into a workflow. C3 Week 3 students build at least one of these for homework.

- [/one-pager](one-pager/SKILL.md) — paste a topic, get a self-contained `index.html` in your colors and your tone
- [/deploy](deploy/SKILL.md) — runs `git init` + `gh repo create` + walks you through Cloudflare Pages dashboard, returns the live URL
- [/look-mom](look-mom/SKILL.md) — formats a Slack post for #look-mom with the URL, who it's for, and what it does. Copies to clipboard.
- [/wrap](wrap/SKILL.md) — folder of markdown/images/PDFs → single static `index.html` that lists them

## Why these four

The full loop of building and shipping a site is: make → deploy → share. A skill for each step removes the part you'd otherwise repeat manually every time.

Together they compound. /wrap a folder, /deploy it, /look-mom the URL. Three commands, a live shareable site, and a Slack post about it. About 60 seconds.

## How to install one

1. Pick a skill from above
2. Open its `SKILL.md` file in this repo
3. Save it as `~/.claude/skills/<skill-name>/SKILL.md` on your machine
4. Restart Claude Code (or open a new session)
5. Type `/<skill-name>` to fire it

## Make them yours

Each `SKILL.md` has a "My defaults" section near the top. Edit those to match your colors, fonts, voice, structure. The whole point of skills is they compound on YOU, not on the generic default.

## Or build them with a prompt

If you'd rather have Claude build a customized version from scratch instead of copying these:

```
I want to build a /one-pager skill for myself. It should fire when I ask for a single-page site. Interview me about: my preferred colors, font, structure, and tone for one-pagers. Then write a SKILL.md to ~/.claude/skills/one-pager/SKILL.md. Don't deploy anything, just save the file.
```

Same pattern works for the other three. Replace `/one-pager` with `/deploy`, `/look-mom`, or `/wrap`. Adjust the interview questions for the skill's job.
