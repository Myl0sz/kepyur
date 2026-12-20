# Changelog

## Unreleased

- **Web version on Windows: no more constant stutter.** Chrome on Windows can report USB reads out of order, and keeps
  old ones after a stop; both made the stream restart every few seconds.
- **Shorter picture break-ups after lost USB data.** A short USB hiccup (about 6 to 100 ms) could keep the picture
  broken for seconds on a strong signal; it now nearly always comes back at once. Seen on Windows.

## v0.1.0 — 2026-12-17

- **HDZero support removed.** Kepyur is analog only.
