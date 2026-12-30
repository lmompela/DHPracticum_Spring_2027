# Digital Humanities Practicum

University of Miami — Graduate Certificate in Digital Humanities.

This repository contains the Jekyll course website and teaching resources for the redesigned practicum. The course integrates humanities research, corpus linguistics, NLP and reproducible computational workflows.

The personal GitHub repository for Spring 2027 is <https://github.com/lmompela/DHPracticum_Spring_2027>. The planned GitHub Pages address is <http://ludovic-mompelat.com/DHPracticum_Spring_2027/>.
## Repository organization

| Directory | Purpose |
|---|---|
| `sessions/` | Session indexes, lectures, activities and notebooks |
| `assignments/` | Cumulative research assignments and the final project |
| `tutorials/` | Reusable technical instructions |
| `templates/` | Reusable research and website templates |
| `course/` | Materials intended for student research repositories |
| `infrastructure/` | Technical architecture and future automation |
| `pedagogy/` | Instructor planning and course development |
| `archive/` | Legacy course materials retained for reference |
| `_includes/`, `_layouts/`, `public/` | Existing Jekyll theme infrastructure |

The main website pages are `index.md`, `about.md` and `schedule.md`; assignment, tutorial and resource landing pages provide the primary student navigation. Session pages use explicit permalinks and Jekyll's `relative_url` filter for internal links.

Optional session extensions live alongside a main lesson at `sessions/SESSION-DIRECTORY/extensions.md`, with permalink `/sessions/SESSION-DIRECTORY/extensions/`. Add a link directly in the main `index.md` only when an extensions page exists; the layout does not insert navigation automatically. For a link within an optional reference section, use `<div class="session-extension-reference" markdown="1">` with a Markdown link such as `[Explore further]({{ '/sessions/SESSION-DIRECTORY/extensions/' | relative_url }}) · Optional`. The extension front matter uses `layout: session-extension`, `title`, `permalink`, `session_url`, `session_title` and `section_level` (2 for `##` extension headings, 3 for `###`); give each extension heading a stable explicit ID such as `{#further-example}`. The layout provides the introduction styling, table of contents and return links; use the standard activity components for investigations. In the main lesson, authors can also invite readers at natural transitions with an `<aside class="session-extension-link" markdown="1">` containing `**Explore further · Optional**`, a linked extension title and a short description. Use `relative_url` for the extension URL and append its heading ID (for example, `#further-example`). Keep required classroom or assignment instructions in the main lesson, not in the extensions.

After `jekyll build`, run `python -m unittest discover -s test -p session_extensions_test.py` to check generated session links, navigation and activity markup.


The minimal Jekyll website starter is in `templates/minimal-jekyll/`. It has no theme or plugin dependency; see its README before adapting it.


The earlier Spring 2023 course is available at <https://susannalles.github.io/DHPracticum_Spring23/>. Preserve original authorship and attribution when adapting its materials.
