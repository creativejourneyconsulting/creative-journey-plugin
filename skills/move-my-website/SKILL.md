---
name: move-my-website
description: Put a website the person already made (in this chat, in a canvas, with another tool, or files or a zip they uploaded) on Creative Journey, keeping their design. Use when they say "put my website live", "host this site", or "move the site I made to Creative Journey".
---
# Put their website on Creative Journey

1. Gather every file of the site they made: the HTML pages, the CSS, any scripts, and their photos, icons and fonts.
   If they uploaded a zip, open it and use its files. A single HTML page is fine: it becomes the home page.
2. It must be finished files a browser can open. If it's a project that has to be built first (React, Vite, Next and
   the like), build or export it to plain HTML, CSS and JavaScript before sending it; Studio doesn't build sites.
3. Call `create_site` with the business name and all the files: text files as they are, photos and fonts with
   `"encoding": "base64"` (or keep their photo links). Leave out `madeHere`. Don't redesign or restyle it; their design
   is kept exactly.
4. If it reports something to fix (no home page, a file too big), fix just that and call it again.
5. Show it with `show_preview`. Tell them it's theirs now and private: it goes live on its own address when they say
   **publish**, and its contact form then sends to their Messages in Creative Journey Studio. They can change it any
   time by asking here.
6. If the website is live somewhere else today and they want to move it, read it with `read_website` to check nothing
   is missed, and keep the same page addresses so their links keep working.
