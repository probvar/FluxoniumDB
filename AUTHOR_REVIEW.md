# Author review log

This file records how much Paul (the human author) has reviewed what is on `main`. Branches carry no entry and
are work in progress. Every PR into `main` adds one entry at the top. The `author-review` check fails the PR
otherwise.

Understanding levels:
- **0**: not read (merged for availability only)
- **1**: skimmed the diff and outputs
- **2**: read the code or text and ran it or checked its outputs
- **3**: could re-derive or rewrite it without the agent
- **uncertain**: on `main` without a review recorded (the repo's history from before this log, or a setup PR).
  Paul replaces it with a level when he reviews that work.

<!-- Copy this block to the top of the entries for each PR. -->
## YYYY-MM-DD: <PR title or #number>
- **Level:** 0 / 1 / 2 / 3 / uncertain
- **What Paul checked:** e.g. diagnostic plots, tests run, limiting cases, compared with measured data
- **Not checked / caveats:**
- **Agents:** e.g. Claude (claude-opus-5-5@high) wrote X; Codex (gpt-6.3-astra@high) reviewed
- **Agent effort:** rough session count and time, or token usage if known
- **Transcripts:** `claude:<session id>`, `codex:<id>` (see `lessons/transcript-provenance.md`)
- **agent-config commit:** `<short sha>`

## Entries

## 2026-12-16: repo standard v1 set up
- **Level:** uncertain
- **What Paul checked:** nothing yet. Everything on `main` before this entry predates the log and has no recorded review.
- **Not checked / caveats:** the whole existing history.
- **Agents:** setup files from agent-config `skills/repo-standard` (templates, DATA.md rows from `projects.toml`).
- **Transcripts:** see the setup commit's `Session:` trailer.
