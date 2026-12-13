# Growing a useful collection

The first milestone established a local engine, studio, CLI, twelve geometric styles, and scan feedback. The second added nine procedural materials, local image integration, content-aware QR mask selection, and automatic scan-guided refinement. The third added 14 source-credited styles across symbols, finder eyes, craft patterns, depth, light, and motion. The long-term goal is a broad vocabulary of useful QR treatments with measured limitations, not a large list of cosmetic aliases.

See [the research comparison](RESEARCH.md) for image-generation reference points and remaining gaps, and the [style atlas](STYLE-ATLAS.md) for the broader source survey and implementation map.

## Order of work

Three stages, in order: **coverage and composition** (rendering primitives, border compositors,
palettes, payload builders, versioned recipes), then **stronger evidence** (device and print
testing, robustness measurements, worker scanning, reproducible scan reports), then **guided
exploration** (natural-language recipes, generated textures, objective search, QR-conditioned
scenes). Each item is a task in [TASKS.md](../TASKS.md).

No finite first milestone can support every describable treatment. Each new family should bring an extensible mechanism, useful examples, and evidence about when it works.
