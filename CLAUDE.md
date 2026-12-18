# Teacher Tools (jzacour.github.io)

James's interim home for teacher tools while mrzacour.com is blocked by the school board. Same layout and workflow as `D:\claude\mrzacour`: plain static files in `public/`, `artifacts.json` maps each page to its artifact slug, and the `update-site` helper works here with site name `teacher-tools`:

    node D:\claude\site-tools\site.mjs place teacher-tools <name> <downloaded folder>
    node D:\claude\site-tools\site.mjs add teacher-tools <name> --slug S --section tools|worksheets|activities|utilities --title T --desc D
    node D:\claude\site-tools\site.mjs publish teacher-tools "<message>"

- Hosting: GitHub Pages from repo `jzacour/jzacour.github.io`, deployed by `.github/workflows/pages.yml` (publishes `public/`) on every push to `main`. Live at https://jzacour.github.io.
- Linked from James's teacher Google Site as "Teacher Tools".
- This repo never changes mrzacour.com. Pages copied from mrzacour (graph paper, axes, slope worksheet, math maze) keep their sheet-footer hooks; see mrzacour's CLAUDE.md "Footer on printable sheets" if one is re-copied from its artifact.
- `zhome.js` here is mrzacour's with the home button and licence link pointing to this site, and it pins the licence line small on side-by-side pages (body is a flex row or grid, like MathSheets) so it doesn't squeeze them.
- Python Playground is linked at `/python-playground/`, served by its own repo's Pages (`jzacour/python-playground`), not copied here.
- Front-page order and categories come from the Claude Sheet "Teacher Tools order" (https://claude.ai/artifact/11bM2dcxDdwb9FZgxvhXWT, slug 00152a82-4fbc-4701-80ac-02b088cbfa94, workbook node 76cf5aca-e5e6, sheet "Page order": row 2 has the four category names in A-D, and each column lists its tools top to bottom by name, no dropdowns). James cuts and pastes names between columns; when he asks to repost, rebuild index.html in that order, keeping each tool's description. Activity makers (id `activities`) sits between Worksheet makers and Utilities; it is empty until he puts items in it, and an empty section stays off the page.

## Front-page boxes (both sites)

`node D:\claude\site-tools\front-pages.mjs` rebuilds the five category boxes on both front pages and the full-list pages in `public/more/`. Edit the `ORDER`, `GROUPS` (Activities sub-categories) and `D` (descriptions) at the top of that script to match the order sheet, run it, check, then publish each site. A box shows up to 3 items; a longer one shows its first 2 plus a "See all" link, and each box header links to its `/more/` page. Avoid the word "games" in category names and descriptions.
