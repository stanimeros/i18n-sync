# i18n-sync

Keep every locale file of your project in sync using an LLM (Google Gemini or Anthropic Claude).

**Any language can be the source of a change.** If a human edits the Greek string for a key, all other languages
(English included) are updated from Greek. Change detection uses a committed lock file of per-key, per-language
hashes, so it needs no particular git workflow.

- Zero runtime dependencies (Node >= 20, global `fetch`). The Claude provider needs the optional `@anthropic-ai/sdk` peer dependency.
- Token usage and cost are reported after every run; `--dry-run` / `--check` print an estimate.
- Optional second-model review of translations.
- Formats: nested JSON (i18next style, optional namespaces) and Flutter ARB.
- Placeholders (`{{x}}`, ICU `{x}` / plural / select) and HTML tags are validated; bad results are retried, then skipped.
- Minimal-edit updates: when a source string changes, the model gets the previous source and the current translation and is asked to change only what is needed.

## Install

```sh
npx github:stanimeros/i18n-sync --help      # no install
npm install --save-dev @stanimeros/i18n-sync   # as a dev dependency
```

## Quick start

```sh
npx i18n-sync init            # writes i18n-sync.config.json
export GEMINI_API_KEY=...     # or put it in a .env file (ANTHROPIC_API_KEY for Claude)
npx i18n-sync --dry-run       # see what would happen
npx i18n-sync                 # translate, write files, update i18n.lock.json
```

Commit `i18n.lock.json` together with your locale files.

## How it works

A committed lock file stores a hash of every string in every language. On each run, whichever language changed
becomes the source for that key, and the rest are translated from it. If several languages changed, the primary wins.
Placeholders and HTML tags are checked on every result.

Fixing a typo in one language only? Edit it, then `npx i18n-sync accept --lang <code> --only <key>` so it doesn't
spread to the others.

## CI

```yaml
- run: npx i18n-sync --check   # exit 1 if translations are out of date; no API key, no network
```

## More

[Config options, cost, the review step, change-detection rules, formats and FAQ](https://github.com/stanimeros/i18n-sync/blob/main/docs/reference.md).

## License

MIT
