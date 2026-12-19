# Talk, extract, equip

A short talk introducing three tools. The audience decides how to apply them.

1. **Talk.** Make one call from R using a prompt file with named parts. The note remains separate.
2. **Extract.** Use a schema to produce one row of demographics per fictional parent note from the prevention-program assignment.
3. **Equip.** Give the model access to a calculator; R performs the arithmetic.

```bash
cd analisis-cualitativo
quarto render index.qmd --to revealjs
open _site/index.html
```

## Files

```
analisis-cualitativo/
├── index.qmd
├── narratives/P01.md … P10.md    fictional parent notes
└── prompts/
    ├── one_call.md
    └── extract.md
```

Use this folder as the working directory. The API key goes in `~/.Renviron`. The notes are fictional.