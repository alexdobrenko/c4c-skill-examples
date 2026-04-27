---
name: wrap
description: Fire when I say "wrap this folder into a site", "turn these files into a website", or "make a site from this stuff". Takes a folder of files (markdown, images, PDFs) and generates a static index.html that lists and links them.
---

# /wrap

Turn a folder of files into a single static site.

## What to do

1. Scan the current folder. Find: `.md`, `.html`, `.pdf`, image files (`.png`, `.jpg`, `.gif`, `.webp`).
2. Generate `index.html` with this structure:
   - Title: name of the current folder, prettied up (replace dashes with spaces, title case)
   - Subtitle: "X files. last updated [date]"
   - List of files grouped by type
   - Each file is a clickable link to itself (relative path)
   - For markdown files under 500 lines, render them inline with a show/hide toggle
   - Image files render as a gallery grid with click-to-fullsize
3. Use my /one-pager defaults for colors and fonts. If I don't have a /one-pager skill yet, use simple system defaults (no Google Fonts, just system-ui).
4. Save `index.html` to the same folder.
5. Tell me the file path so I can open it.

## Hard rules

- Don't move or rename the files in the folder.
- Don't generate placeholder content. Only list what's actually there.
- Don't include hidden files (`.DS_Store`, `.git`, etc).
- Once you've made the site, the /deploy skill takes it live. Don't combine the steps.
