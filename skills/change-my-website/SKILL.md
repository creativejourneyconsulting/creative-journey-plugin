---
name: change-my-website
description: Look at or change a website the person has on Creative Journey (words, prices, hours, photos, colors, sections, pages), or answer questions about what it says. Use when someone asks about or wants changes to their Creative Journey site.
---
# Change a website they have

1. Read `guide-changing.md` (in this skill's folder) once and follow it.
2. Find the site with `list_sites`; if it's unclear which one, ask. Then `get_site` for its pages, files and version.
3. Use the lightest way that does the job:
   - a question ("what does my site say about hours?"): `read_files` with `as: "text"`, and change nothing;
   - a small change: `read_files` for that page, then `edit_file` with the exact old text and the new text. Change the
     same fact everywhere it appears;
   - a bigger change (a new page or section, a redesign): `read_files` for what you need, then `write_files` with the
     whole changed files and the version you read.
4. If Studio says the site changed since you read it, read it again and redo the change. Never guess a file.
5. Show the result with `show_preview` and say in a sentence what changed. Everything waits on the private preview.
6. Call `publish` only when they say to publish. `discard_changes` throws away everything not yet published, only if
   they ask.
