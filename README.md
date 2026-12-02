# sift-fetch-tests

Saved web pages for testing [sift-fetch](https://github.com/gaperton/sift-fetch)'s main-content
extraction (the `snap` set of its benchmark). Kept out of the sift-fetch repository so the Hermes
plugin installs small: `python bench/data/fetch.py snap` in sift-fetch downloads these files at a
pinned commit and checks each one's SHA-256.

## snapshots/

- 42 pages people actually search for: docs, articles, Q&A, news front pages, JS-heavy sites.
- Rendered in headless Chromium on 2026-11-28: the DOM before overlay cleanup, scripts stripped,
  `<base href>` set to the original URL so relative links resolve. Seven files later got a
  `<meta charset="utf-8">`.
- `manifest.json` lists 45 URLs with a category and phrases the main content must contain; three have
  no page (`18` is a PDF, `28` and `37` were blocked by anti-bot protection).
- No full reference text: compare extractor versions against each other (size, junk, must-contain
  phrases) or with an LLM judge against the page source.

The pages belong to their publishers. They are here only to test text extraction; no license is
granted for them.
