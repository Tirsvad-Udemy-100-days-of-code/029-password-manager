[English](Development) · **Dansk** · [Bahasa Melayu](Development-ms)

# Udvikling

## Projektets opbygning

- `src/mypass/`: programmet
- `tests/`: pytest-tests
- `docs/`: projektdokumenter, ADR og skærmbilleder
- `docs/wiki/`: kilderne til denne wiki

## Kør testene

```bash
python -m pip install -e ".[dev]"
python -m pytest
```

## Kontinuerlig integration

Workflowet `.gitea/workflows/ci.yml` installerer projektet, kontrollerer formatering, lint, typer og YAML og kører pytest ved hvert push og hver pull request.

## Kildedokumentation

Byg HTML-dokumentationen med Doxygen; åbn derefter `docs/doxygen/html/index.html`.

```bash
doxygen Doxyfile
```

## Udgivelse af wikien

Siderne i `docs/wiki/` udgives til denne wiki, når en ændring af dem er flettet ind i `main`, af et scoped workflow, som git-værten leverer til repositoriet (`publish-wiki-pages.yml` fra `TirSystem/git-workflows`); repositoriet har ikke noget eget workflow til det. Ret filerne i `docs/wiki/`, ikke siderne i webgrænsefladen: sider, der kun findes i wikien, bliver bevaret.

## Designbeslutning

Udklipsholderen bruger Tkinters egne metoder i stedet for `pyperclip`, så intet skal installeres (ADR-0001 i `docs/adr/`).
