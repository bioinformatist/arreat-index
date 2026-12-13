# Product Boundaries

- A market scope combines a season scope (non-season or latest season) with a
  play mode (normal or hardcore). `新赛季` and `赛季` both mean latest season.
- DD373 support is limited to `非赛季(术士君临)`,
  `非赛季专家(术士君临)`, `新赛季(术士君临)` / `赛季(术士君临)`, and
  `新赛季专家(术士君临)` / `赛季专家(术士君临)`.
- Pre-`术士君临` servers are unsupported. Never select a legacy server or use
  one as a fallback.
- Initial testing defaults to non-season normal, while explicit season and
  play-mode choices must remain available for later UI use.
- An unavailable supported market scope and a scope with no comparable current
  asks are market states. Malformed or ambiguous provider taxonomy is a
  provider failure.
- Arreat Index is read-only market intelligence. It may retrieve current asks
  and produce statistics or analysis, but it must never perform or automate a
  transaction: no posting or editing listings, placing orders, purchasing,
  bargaining, contacting sellers, payment, inventory reservation, or other
  provider-account mutation.

## Baal-run research

- Treat read-only runtime observation of the Throne of Destruction as the main
  research path for detecting the end of the five waves. Do not defer it or
  substitute logs or image recognition solely to avoid maintenance after D2R
  updates. The target ends after wave five; fighting Baal is out of scope.
- Review upstream community implementations before repeating experiments.
  Record the source, revision, game edition, and what the evidence actually
  supports. Reuse relevant ideas and license-compatible code where applicable;
  old clients and other regions are leads, not proof for the current CN build.
- Validate offline with a known game build. Distinguish a preloaded portal
  object from one that has opened. Include pre-open, opening, confirmed-open,
  and next-run reset observations, plus a negative control such as a town
  portal or temporarily unloaded room. A missing object or an unverified build
  means unknown, not wave completion. Keep version-specific observations and
  regression fixtures separate from game-independent logic.
- Keep state observation separate from input. Read-only observation does not
  make automated joining, portal entry, or leaving read-only. Do not bypass
  anti-cheat, inject code, or write to game memory. Do not validate behavior by
  automating online ladder play.
