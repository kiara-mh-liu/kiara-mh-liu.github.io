Archived webnovels project page (formerly /projects/2_project/), not built into the site.

- 2_project.md: the page (was in _projects/)
- references.bib: works it cites (was in _bibliography/)
- tka.jpeg: its thumbnail (was in assets/img/)

To restore: move each file back to its original folder and set the page's `category:` to `work`.
Its citations come from references.bib, while the site reads papers.bib by default, so either
change each `{% cite key %}` to `{% cite key --file references %}` or copy the entries into papers.bib.
