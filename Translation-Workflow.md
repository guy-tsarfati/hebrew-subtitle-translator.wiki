# Translation Workflow

Use the synchronized English SRT as the authority for meaning, cue IDs, order, and timing. Read the [translation rules](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/references/translation-rules.md), [gender guide](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/references/gender-consistency.md), and [editorial guide](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/references/editorial-review.md) before working on a real file.

## 1. Prepare cue-locked batches

Follow [[Getting Started]] and inspect `work/manifest.json`. Choose the SDH policy and resolve any source-bound cleanup decisions before translation. A typical `prepare` uses batches of 30 cues with four neighboring cues on each side for context. Context helps interpretation but must never be moved into another cue.

## 2. Translate every record

For each `work/batches/batch_*.json`, create one JSON array in `work/translated_batches/`, containing exactly one `cue_id` and `text` record per batch item:

```json
[
  {"cue_id": 101, "text": "שלום, קפטן."},
  {"cue_id": 102, "text": ""}
]
```

An empty `text` is appropriate only when the manifest marks the cue as non-translatable after reviewed cleanup. Translate lyrics but remove music-note glyphs. Preserve meaningful HTML tags. Do not insert bidirectional control characters manually. Avoid filler such as "תרגום חסר" and never shift dialogue across cue boundaries.

Merge and validate after **all** batches are finished:

```bash
python3 scripts/srt_pipeline.py merge \
  --input-dir work/translated_batches --output work/translations.json
python3 scripts/srt_pipeline.py validate \
  --manifest work/manifest.json --translations work/translations.json --strict
```

## 3. Review against English, cue by cue

```bash
python3 scripts/review_translation.py prepare \
  --manifest work/manifest.json --translations work/translations.json \
  --work-dir work/review-inputs
```

Review **every** original cue, including removed descriptions and credits. Compare meaning, negation, quantities, names, humor, idioms, tone, grammatical gender, speaker, addressee, line length, and the source cleanup. Assemble `work/review.json` in the [documented review format](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/references/editorial-review.md), using the hashes supplied by the review inputs. An accepted decision retains good wording, a corrected decision changes only its own cue, and an unresolved decision records what remains uncertain. The tool enforces coverage and source binding, but cannot judge whether the review was thoughtful.

```bash
python3 scripts/review_translation.py apply \
  --manifest work/manifest.json --translations work/translations.json \
  --review work/review.json --output work/reviewed-translations.json \
  --report work/editorial-report.json
```

## 4. Build, audit, and inspect

```bash
python3 scripts/srt_pipeline.py build \
  --manifest work/manifest.json --translations work/reviewed-translations.json \
  --output output.he.srt --strict
python3 scripts/srt_pipeline.py audit \
  --source input.en.srt --target output.he.srt \
  --report work/qa-report.json --sdh-mode remove
```

Use the same `--sdh-mode` and `--cleanup-decisions` file in `prepare`, `import-target` when used, and `audit`. Require a structural PASS, resolve actionable warnings, and visually inspect punctuation and mixed Hebrew/Latin lines in the intended player when possible. If you edit the content after review, regenerate the review for the changed version, rebuild, and audit again.

For a structurally aligned Hebrew SRT that needs polishing, `import-target` can create `translations.json`. If cue IDs or timing do not align, obtain the matching release or use a cue-by-cue repair from English. Do not force alignment.
