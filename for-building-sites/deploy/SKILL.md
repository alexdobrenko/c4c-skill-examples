---
name: deploy
description: Fire when I say "deploy this", "push it live", "ship it", or right after I finish a one-pager. Runs the full path: git init (if needed), push to GitHub via gh CLI, then walks me through Cloudflare Pages dashboard. Returns the live URL.
---

# /deploy

Take the current folder and ship it live.

## What to do

1. Confirm there's an `index.html` in the current folder. If not, ask me what to deploy.
2. Run these commands one at a time. Show me the output of each before continuing:

```bash
git init
git add .
git commit -m "deploy"
gh repo create $(basename $(pwd)) --public --source=. --push
```

3. Print the GitHub URL. Wait for me to confirm.
4. Walk me through Cloudflare Pages, step by step:
   - Open https://dash.cloudflare.com (sign in with GitHub if not already)
   - Workers and Pages, then Create, then Pages, then Connect to Git
   - Pick the repo we just made, branch `main`, no build command, Save and Deploy
5. Wait for me to paste the live URL back.
6. Tell me: "Live at [URL]. Push more changes anytime, the site auto-updates."

## When something errors

Don't guess. Show me the error and ask: "I got [X]. Want me to try [Y]?" Wait for my answer.

## Hard rules

- Don't run any of the commands without showing me the output first.
- Don't try to skip the dashboard step with wrangler. The dashboard does Git Integration, which auto-deploys on every push. Wrangler is one-shot.
- If I already have a GitHub repo for this project, skip steps 1 through 3 and go straight to the dashboard.
