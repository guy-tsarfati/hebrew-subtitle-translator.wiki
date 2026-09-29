# Quality and Troubleshooting

The tools check structure and surface possible quality problems. They cannot certify that Hebrew phrasing preserves English meaning or that every player renders RTL identically. The [QA rules](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/references/qa-rules.md) define the full review.

## What a PASS means

The audit checks emitted cue IDs, source order and timing, UTF-8 BOM, RTL line controls, blank overlays, and the selected cleanup policy. Gaps in cue numbers are valid when a reviewed non-dialogue cue was omitted. A structural PASS is required, then every warning and unresolved editorial issue still needs a decision.

At final review, check the beginning, middle, and end, omitted-cue boundaries, sentence punctuation, mixed Hebrew/Latin text, gender-sensitive lines, and any unusually repetitive or fast subtitles. The 20 visible characters-per-second warning is an internal review trigger, not a universal standard.

## Common problems

| Symptom | Action |
| --- | --- |
| Missing or duplicate cue IDs | Ensure every source cue has exactly one translation JSON record. Include an empty record only for a confirmed omitted cue. |
| A blank subtitle appears | Do not emit whitespace or invisible bidi controls. Rebuild from the manifest and reviewed translations. |
| Timing or cue count differs | Check that the English SRT matches the target release. Never shift, renumber, or retime to silence the audit. |
| Legacy file fails to decode | Inspect the text and explicitly choose `--source-encoding` or `--target-encoding`. A successful decode alone does not prove the right encoding. |
| Credit or SDH remains | Inspect candidates and context. Use a source-bound cleanup decision and pass the same file to prepare/import/audit. |
| A film credit was removed | Correct the source cleanup decision and prepare again. Do not patch the translation JSON to hide the error. |
| Review file is stale | Recreate review inputs after changing manifest or translations, then review every cue again. |
| English-heavy or no-Hebrew warning | Check the source. Proper names, acronyms, or formulas may be intentional, but dialogue must be translated. Document legitimate exceptions. |
| RTL punctuation looks wrong | Build with the bundled controls and inspect the actual player. Do not change direction controls globally without a player test. |

## Run the synthetic regressions

```bash
python3 scripts/test_srt_pipeline.py
python3 -m unittest discover -s scripts -p 'test_quality_upgrade.py' -v
```

These tests exercise structural and cleanup behavior with synthetic examples. They do not measure feature-length translation quality. If you report results, distinguish script tests, full bilingual review coverage, unresolved issues, and observed player rendering.
