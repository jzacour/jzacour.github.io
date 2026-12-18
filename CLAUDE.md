# Teacher Tools (jzacour.github.io)

James's interim home for teacher tools while mrzacour.com is blocked by the school board. Same layout and workflow as `D:\claude\mrzacour`: plain static files in `public/`, `artifacts.json` maps each page to its artifact slug, and the `update-site` helper works here with site name `teacher-tools`:

    node D:\claude\site-tools\site.mjs place teacher-tools <name> <downloaded folder>
    node D:\claude\site-tools\site.mjs add teacher-tools <name> --slug S --section tools|worksheets|utilities --title T --desc D
    node D:\claude\site-tools\site.mjs publish teacher-tools "<message>"

- Hosting: GitHub Pages from repo `jzacour/jzacour.github.io`, deployed by `.github/workflows/pages.yml` (publishes `public/`) on every push to `main`. Live at https://jzacour.github.io.
- Linked from James's teacher Google Site as "Teacher Tools".
- This repo never changes mrzacour.com. Pages copied from mrzacour (graph paper, axes, slope worksheet, math maze) keep their sheet-footer hooks; see mrzacour's CLAUDE.md "Footer on printable sheets" if one is re-copied from its artifact.
- `zhome.js` here is mrzacour's with the home button and licence link pointing to this site, and it pins the licence line small on side-by-side pages (body is a flex row or grid, like MathSheets) so it doesn't squeeze them.
- Python Playground is linked at `/python-playground/`, served by its own repo's Pages (`jzacour/python-playground`), not copied here.
