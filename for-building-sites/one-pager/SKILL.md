---
name: one-pager
description: Fire when I say "make me a one-pager", "build a single-page site", or "spin up a quick site for [person/topic]". Generates a self-contained index.html with my colors, my voice, and my preferred structure for one-page sites. Saves the file locally. Doesn't deploy.
---

# /one-pager

Build a one-page website. Save it as `index.html` in the current directory. Don't deploy. The /deploy skill handles that next.

## My defaults (replace these with yours)

- Colors: peachy coral (#FF5F45) on warm cream (#FAF7F0), with charcoal text
- Font: Space Grotesk for body, Space Mono for accents and labels
- Tone: warm, weird, direct. Fragments are fine.
- Structure: hero, three sections, a CTA, a footer. Mobile-first.

## What to do

1. Ask me ONE clarifying question: "who is this for, and what's the topic in 5 words?"
2. Wait for my answer.
3. Generate `index.html` with the structure above. Use semantic HTML. Inline the CSS in a `<style>` block. No external dependencies except Google Fonts.
4. Save it to `./index.html`.
5. Tell me the file path so I can open it in my browser.

## Hard rules

- Don't deploy. Don't push to GitHub. Just save the file locally.
- Don't use generic AI images. Use real CSS shapes or skip imagery entirely.
- Don't add a contact form unless I asked for one.
- One H1 per page. Always.

## When I edit it

If I tell you to change the page after the first build, edit `index.html` directly. Don't make a copy. Don't ask if I want to start over.
