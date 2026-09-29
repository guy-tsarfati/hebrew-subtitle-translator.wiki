# CueIvrit - Hebrew Subtitle Translator

Welcome to the wiki for [CueIvrit](https://github.com/guy-tsarfati/hebrew-subtitle-translator), an agent skill for English-to-Hebrew SRT subtitles.

This project helps an AI assistant or human translator turn a synchronized English SRT into natural Hebrew subtitles while retaining the English cue IDs, order, timing, and positioning. Its Python tools prepare cue-locked batches, validate translations, build an RTL SRT, and audit the result. The tools do **not** translate or certify meaning by themselves.

## Start here

1. [[Getting Started]] - install the skill and prepare a source file.
2. [[Translation Workflow]] - translate, review every cue, build, and audit.
3. [[Credits and SDH]] - remove verified subtitle-site credits and manage accessibility descriptions safely.
4. [[Quality and Troubleshooting]] - interpret validation, fix common problems, and run tests.

For the agent's authoritative operating instructions, see [SKILL.md](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/SKILL.md). The [reference files](https://github.com/guy-tsarfati/hebrew-subtitle-translator/tree/main/references) contain the detailed translation, gender, cleanup, editorial, and QA rules.

## Core promises and limits

- Every dialogue and lyric cue stays in its source time window. Confirmed non-dialogue cues may be omitted without renumbering later cues.
- A complete bilingual editorial review covers every original cue, including omissions. Structural checks are additional evidence, not proof of a faithful translation.
- Output uses UTF-8 with BOM and the project's RTL controls. Check the intended player visually when practical.
- Bring a synchronized English SRT for the same release. Video transcription and automatic retiming are outside the bundled workflow.

הסקיל CueIvrit מיועד לתרגום כתוביות מאנגלית לעברית תוך שמירה על הזמנים ומספרי הכתוביות, ובדיקה אנושית של כל שורה.

The code and documentation are available under the [MIT license](https://github.com/guy-tsarfati/hebrew-subtitle-translator/blob/main/LICENSE). Source subtitle files may have separate rights.
