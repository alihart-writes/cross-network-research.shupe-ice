# Cross-Network Explorer
The Autonomous Archive — Ali Hart. Research snapshot: 25 December 2026.

## Publish on GitHub Pages
For a new repository, upload the contents of this folder (not the ZIP itself) to its root. Enable Pages from the main branch / root. For an existing project, upload this entire folder as `combined-network/` and optionally add a link to `combined-network/index.html` in its homepage. No build, API key, CDN, or dependencies are required. Open index.html locally to preview.

- index.html — explorer interface
- style.css — responsive design
- app.js — search, node selection, evidence inspector, SVG zoom/pan and shortest paths
- network-data.js — full imported graphs plus separately researched bridges
- cross-network-evidence.csv — new bridge register, including date, classification and primary/public-source URLs

## Evidence rules
217 published Shupe entities and 3,539 archive relationship records, plus 65 contractor entities and 77 contractor records, were imported from the saved project ZIPs. No exact normalized display-name overlap was detected. Seventeen cross-network links were documented or contextualized through public sources. Thirteen are documented interactions (including adversarial relationships); four are policy-target or public-criticism links, not direct interpersonal contact. The graph retains original archive page citations, links to contractor sources, and separates the two datasets. Shupe archive references are not independently re-audited; withheld candidate names remain excluded. Alias email addresses are not imported. The bridge claims are limited to the source event or relationship, not proof of involvement in the other research area. Never infer coordination, culpability, membership or endorsement from graph proximity. Dates/statuses reflect source claims at the time. Corporate divisions and affiliates are qualified in notes.

The shortest path feature uses an undirected traversal of the selected relationship categories and represents a chain of evidence records, not a causal chain. Shared-page co-occurrences are excluded by default, and contextual policy edges may be disabled. Use the documented-only filter to avoid archive header and weak-reference paths.
