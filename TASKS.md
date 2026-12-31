# Still QR: work

The work list for this repository, in [Tasklines](https://github.com/curtcox/todo/blob/v0.2.0/docs/formats/tasklines.md):
the only record of what is done and what is left. [docs/ROADMAP.md](docs/ROADMAP.md) holds the
collection strategy; [docs/RESEARCH.md](docs/RESEARCH.md), [docs/STYLE-ATLAS.md](docs/STYLE-ATLAS.md)
and [docs/STYLE-RESEARCH-2.md](docs/STYLE-RESEARCH-2.md) the research behind it. Agents: see "Work
tracking" in [AGENTS.md](AGENTS.md).

This list started on 2026-12-12 from the roadmap; curt may prune it.

- @curt Owner can:decide,review,release,secrets,ops,legal
- @claude Coding agent can:ts,css,html,tests,docs

## Milestones

- [x] Local engine, studio, CLI, twelve geometric styles and scan feedback ^m1
- [x] Procedural materials, local image integration, content-aware masks, scan-guided refinement ^m2
- [x] Source-credited styles: symbols, finder eyes, craft patterns, depth, light, motion ^m3
- [x] Second survey, an independent decoder (ZXing-C++ in `npm run assess`) and the film collection: 90 presets ^m4 done:2026-09-27

## Coverage and composition

From the roadmap's "Next".

- [ ] Rendering primitives: continuous contours, cut-corner tiles, calligraphic strokes, stippling, engraving, pixel sprites, two-tone print patterns ^primitives
- [ ] Border compositors for labels, captions, brand marks, cut lines, product tags and scan instructions, keeping the clear margin ^border-compositors
- [ ] Palette collections: one-color print, high-contrast screen, seasonal packaging, risograph-style separations, metallic-look screen art ^palettes
- [ ] Payload builders for Wi-Fi, contacts, calendar events, email, SMS and location, with escaping and length feedback ^payload-builders
- [ ] Versioned recipe schemas with migrations, and a searchable local gallery with favorites and batch exports ^recipe-versions

## Stronger evidence

From the roadmap's first "Then".

- [-] A device and print test matrix ^device-matrix needs:ops who:curt
  Owner 2026-12-31 (asked in session): close the small device checks and say in the docs what has not been tried on real hardware. A bug report reopens it.
- [ ] Measure perspective, noise, JPEG compression, lighting gradients, occlusion, dot gain and physical size at a given DPI ^robustness
- [ ] Worker-based browser scanning for dense codes and maximum-size exports ^worker-scan
- [ ] Reproducible scan reports kept with style contributions, naming the exact payloads and conditions ^scan-reports

## Guided exploration

From the roadmap's last "Then".

- [ ] Natural-language descriptions mapped to constrained recipes ^nl-recipes
- [-] Optional generated textures and illustrations through local models or configured providers ^generated-textures needs:decide who:curt
  Owner 2026-12-16 (asked in session): not now; the app stays offline with no model
- [ ] Search combinations for visual objectives under scan checks, with exact recipe provenance ^objective-search
- [ ] QR-conditioned scene generation, negative-space motifs and controlled distortion for image integration ^qr-scenes
- [x] Say in the docs what has not been tried on real hardware: scanning across phones and on paper ^untested-hardware who:claude needs:docs done:2026-12-31
  Owner 2026-12-31 (asked in session): close the small device checks and say in the docs what has not been tried on real hardware. A bug report reopens it.
  Done 2026-12-31: README.md, "Not tried on real hardware".
