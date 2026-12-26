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


The minimal Jekyll website starter is in `templates/minimal-jekyll/`. It has no theme or plugin dependency; see its README before adapting it.


The earlier Spring 2023 course is available at <https://susannalles.github.io/DHPracticum_Spring23/>. Preserve original authorship and attribution when adapting its materials.
