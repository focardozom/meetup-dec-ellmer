# Talk, extract, equip

A short talk introducing three tools. The audience decides how to apply them.

## Event

Presented by Francisco Cardozo, PhD, at the Ghana R Users Community's Masterclass Meetup Series, for the session “Extraction from Interview for Qualitative Research.”

- **Date and time:** December 19, 2026, at 7:00 p.m. GMT
- **Venue:** Zoom
- **Presenter:** Postdoctoral Fellow, University of Miami Miller School of Medicine

## The talk

1. **Talk.** Make one call from R using a prompt file with named parts. The note remains separate.
2. **Extract.** Use a schema to produce one row of demographics per fictional parent note from the prevention-program assignment.
3. **Equip.** Give the model access to a calculator; R performs the arithmetic.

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