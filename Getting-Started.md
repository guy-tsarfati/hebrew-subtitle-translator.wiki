# Getting Started

## Requirements

- Python 3.10 or newer. The bundled scripts use the standard library only.
- A synchronized English `.srt` file matching the release you want to translate.
- An AI assistant or a human translator to write and review the Hebrew. The scripts do not call a translation service.

Download or clone the [repository](https://github.com/guy-tsarfati/hebrew-subtitle-translator). Keep `SKILL.md`, `scripts/`, `references/`, `agents/`, and `assets/` together when installing the folder in an assistant that supports skills. If you only want the command-line helpers, run them from the repository root.

```bash
git clone https://github.com/guy-tsarfati/hebrew-subtitle-translator.git
cd hebrew-subtitle-translator
python3 scripts/srt_pipeline.py --help
```

## Prepare your first file

Use a fresh work directory for each source release. Keep the original SRT unchanged. Here the example source is `input.en.srt`.

```bash
python3 scripts/srt_pipeline.py prepare input.en.srt \
  --work-dir work --batch-size 30 --context-window 4 --sdh-mode remove
```

Choose `--sdh-mode keep` if accessibility descriptions should be translated and retained. In `remove` mode, the script removes only recognized descriptions automatically. Review every proposed omission and every unknown bracketed phrase.

Preparation produces `work/manifest.json`, `work/batches/batch_0001.json` and later batches, plus `work/translations.template.json`. Inspect `cue_count`, `credit_candidates`, `cleanup_review`, and the original text. Do not translate the template's empty values as if they were finished subtitles.

For recurring characters, first generate and complete a character template:

```bash
python3 scripts/srt_pipeline.py character-template input.en.srt \
  --output work/character-bible.json
```

Then re-run `prepare` with `--character-bible work/character-bible.json`. A verified series glossary can likewise be loaded with `--glossary path/to/glossary.json`. Do not infer a character's grammatical gender from an actor, appearance, or name alone.

Continue with [[Translation Workflow]]. For credit or SDH decisions, read [[Credits and SDH]] **before** you translate batches. For legacy encodings, explicitly use `--source-encoding cp1255`, `iso-8859-8`, or `cp1252` only after checking the decoded text.
