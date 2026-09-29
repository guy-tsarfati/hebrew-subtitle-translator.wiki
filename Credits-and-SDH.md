# Credits and SDH

Third-party translator, synchronizer, uploader, and subtitle-site promotional credits are removed by default after contextual confirmation. This choice is independent of whether accessibility descriptions (SDH) are kept or removed.

## Recognize credits conservatively

Review `manifest.credit_candidates`, the first and last ten cues, and isolated promotional inserts in the middle. A subtitle-specific attribution plus a handle or promotional slogan is stronger evidence than a bare "Created by" or URL. Preserve film credits, title cards, spoken URLs, lyrics, and character dialogue. If a cue mixes a credit with dialogue, remove only the exact credit span.

Credit detection proposes candidates. It never authorizes automatic deletion. For a confirmed credit, create a decision file tied to the SHA256 of the original SRT bytes:

```json
{
  "source_sha256": "SHA256_OF_ORIGINAL_BYTES",
  "decisions": [
    {
      "cue_id": 1,
      "source_text": "Subtitles by ExampleUser\nHello.",
      "credit_spans": [
        {"start": 0, "end": 25, "text": "Subtitles by ExampleUser\n"}
      ],
      "reason": "Confirmed external subtitle credit, preserve the spoken greeting"
    }
  ]
}
```

The `start` and `end` values are Python character offsets in the exact parser `source_text`, with an exclusive end. In this example the credit plus newline is 25 characters. The script rejects mismatched text and overlapping spans. An entire cue is omitted only if no meaningful content remains. See [credit-cleanup.md](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/references/credit-cleanup.md) for formatting and mixed-cue details.

## SDH descriptions

`--sdh-mode remove` removes a small exact list of known descriptions. Unknown parentheses and brackets remain for review. `--sdh-mode keep` retains and translates descriptions in their original cue and wrapper type. Both modes remove music-note glyphs and retain translated lyrics.

For an additional confirmed sound description, add a decision in the same envelope:

```json
{
  "cue_id": 12,
  "source_text": "(dog barking loudly) Hello.",
  "remove": ["(dog barking loudly)"],
  "reason": "Sound description, preserve the spoken greeting"
}
```

Pass the full decision file with `--cleanup-decisions work/cleanup-decisions.json` on `prepare`, `import-target` if used, and `audit`. Re-run `prepare` after changing decisions. Never hand-edit the manifest to suppress a missing dialogue cue. Do not combine `credit_spans` and explicit `remove` wrappers in the **same cue** decision. Inspect every automatic and manual omission against the raw source in the editorial pass.
