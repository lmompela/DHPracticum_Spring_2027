# Digital Humanities Practicum

University of Miami — Graduate Certificate in Digital Humanities.

This repository contains the Jekyll course website and teaching resources for the redesigned practicum. The course integrates humanities research, corpus linguistics, NLP and reproducible computational workflows.

The personal GitHub repository for Spring 2027 is <https://github.com/lmompela/DHPracticum_Spring_2027>. The planned GitHub Pages address is <https://lmompela.github.io/DHPracticum_Spring_2027/>; publication is separate from creating the repository.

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

The main website pages are `index.md`, `about.md` and `schedule.md`; assignment, tutorial and resource landing pages provide the primary student navigation. Session pages use explicit permalinks and Jekyll's `relative_url` filter for internal links. The sidebar is explicitly configured and does not automatically list pages. The site does not use blog pagination.

The legacy archive, instructor planning, student-repository distribution materials, reusable template source, theme demonstrations and local snapshots are excluded from the generated site. Jekyll exclusions do not make files private: this repository is public, so confidential instructor planning, credentials, private student work and sensitive infrastructure configuration must be kept in a private repository. Local virtual environments and generated build outputs are ignored by Git.

The minimal Jekyll website starter is in `templates/minimal-jekyll/`. It has no theme or plugin dependency; see its README before adapting it.

For the reusable activity and research-material formatting conventions, see [Activity formatting](pedagogy/activity-formatting.md). Session 1 is the initial prototype; other sessions have not been converted.

## Maintenance

Update the schedule and corresponding session pages together. Preview the site with Jekyll before publishing. The repository has no `Gemfile`; with Ruby and Jekyll installed, run `jekyll serve --host 127.0.0.1 --port 4000` from the repository root and open `http://127.0.0.1:4000/DHPracticum_Spring_2027/`. Run `jekyll build` for a one-off build. Check links, navigation and rendered pages after structural changes.

The earlier Spring 2023 course is available at <https://susannalles.github.io/DHPracticum_Spring23/>. Preserve original authorship and attribution when adapting its materials.
