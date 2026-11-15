**English** · [Dansk](Development-da) · [Bahasa Melayu](Development-ms)

# Development

## Project layout

- `src/mypass/`: the application
- `tests/`: pytest tests
- `docs/`: project documents, ADR and screenshots
- `docs/wiki/`: the sources of this wiki

## Run the tests

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

## Continuous integration

The workflow `.gitea/workflows/ci.yml` installs the project, checks formatting, lint, types and YAML, and runs pytest on every push and pull request.

## Source documentation

Build the HTML documentation with Doxygen; open `docs/doxygen/html/index.html` afterwards.

```bash
doxygen Doxyfile
```

## Wiki publishing

The pages in `docs/wiki/` are published to this wiki when a change to them is merged to `main`, by a scoped workflow that the git host delivers to the repository (`publish-wiki-pages.yml` of `TirSystem/git-workflows`); the repository has no workflow of its own for it. Edit the files in `docs/wiki/`, not the pages in the web interface: pages that exist only in the wiki are kept.

## Design decision

The clipboard uses Tkinter's own methods instead of `pyperclip`, so nothing has to be installed (ADR-0001 in `docs/adr/`).
