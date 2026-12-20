# Third-party notices: Clipper

Clipper's source is MIT (see [`LICENSE`](LICENSE)), and that license covers this
repository only. Everything listed below carries its own terms.

## Desert Ant Labs models and SDKs

Licensed under the **Desert Ant Labs Source-Available License**.
Authoritative terms: **<https://license.desertant.com/>** (machine-readable at
<https://license.desertant.com/latest.txt>). Copyright © 2026 Desert Ant Labs B.V.
`SPDX-License-Identifier: LicenseRef-DAL-Source-Available`

In short: free for most apps, and a commercial license is required at scale
(<licensing@desertant.com>). You may
embed the models in your application. You may **not** use the models, their
outputs, or their logs to train a competing on-device model. Apps that ship them
must credit Desert Ant Labs (<https://license.desertant.com/attribution>).

| Package | What it does here |
|---|---|
| [`desert-ant-core`](https://github.com/Desert-Ant-Labs/desert-ant-core) | The three models. `Voz` reads the speech; `Clips` picks which sentences make a clip; `Title` writes the title and description each one is posted under |

The package bundles no weights. The app reads the models from the directory
`mise run models` fills in, and each model carries its own third-party notices
for the upstream weights it was fine-tuned from.

## Desert Ant Labs brand kit

[`desert-ant-swift`](https://github.com/Desert-Ant-Labs/desert-ant-swift)
(product `DesertAntUI`) draws the mark, the loader, the colors, and the
attribution lockup. The code is MIT. The Desert Ant Labs name and mark are
trademarks, and no license here grants rights to them.

## Linked Swift packages

Versions are resolved by SwiftPM against `project.yml`; the generated project
carries the pins.

| Package | License | Copyright |
|---|---|---|
| [Sparkle](https://github.com/sparkle-project/Sparkle) | MIT | © 2006-2013 Andy Matuschak, © 2009-2013 Elgato Systems GmbH, © 2011-2014 Kornel Lesiński, © 2015-2024 Mayur Pawashe, and contributors |
| [swift-argument-parser](https://github.com/apple/swift-argument-parser) | Apache-2.0 | Apple Inc. |

Sparkle ships in the app, and swift-argument-parser ships in the CLI.
