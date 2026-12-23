# PlaceAtlas 227Q Java 21 candidate

Pinned parent: bfc72f5087b131e485e573051aae87e555bf5769. This branch changes ten explicit Record imports, with change notices. Original donor compile failed with 57 errors; the patched 216 source files compiled on Java 21, but 344 warnings remain. PlaceAtlas's independent fixture-only comparison and QR export tests passed; upstream TestNG suite, full reachable-history audit, Maven/OpenRewrite gates and review are NOT complete. Candidate branch only: do not merge or represent as released. Apache 2.0 license retained.
