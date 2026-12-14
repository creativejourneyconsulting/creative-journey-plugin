---
name: redesign-my-website
description: Redesign a business's existing website with Creative Journey, keeping its words, facts and photos. Use when someone shares their current website address or asks to modernize their site.
---
# Redesign a current website

1. Read `guide-making.md` (in this skill's folder).
2. If their website is already on Creative Journey (it's in `list_sites`): read it with `get_site` and `read_files`.
   Otherwise read it with `read_website`. Only the business's own site: if it isn't theirs, ask before reading it.
3. Keep their words and facts (tighten, never invent) and use their own photos by address. Keep the same pages and
   page addresses, so their links keep working.
4. A site already on Creative Journey: tell them first, plainly, that the new design replaces what's on the preview
   and which pages change or go; after they say yes, send the new pages with `write_files`. Their live site doesn't
   change until they publish, and `discard_changes` undoes it.
   A site somewhere else: save the new design with `create_site` (`madeHere: true`) and fix every problem it reports.
5. Show it with `show_preview`. Point out what changed and what stayed. `publish` only when they say so.
