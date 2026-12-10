# TokenFunPlus organization profile

The public organization homepage lives in [profile/README.md](profile/README.md). GitHub displays it at [github.com/tokenfunplus](https://github.com/tokenfunplus).

## Edit the homepage

- Keep copy in English and link only to publicly accessible resources.
- Cove is public and available as a beta for Apple Silicon Macs running macOS 13 or later. Link to its public repository and published release; update versioned download links when a new beta ships.
- Keep project status and processing destinations accurate. Distinguish local history, explicitly installed local models/tools, and chosen cloud Providers.
- Binance Studio is a browser customization tool. Do not describe it as an AI application or an official Binance product.
- Keep shared community-health templates out of this repository unless deliberately intended for all organization repositories.

## Artwork

The organization hero and Binance Studio card use the PNG files in `profile/assets/`. The Cove lead image is the unmodified model comparison capture included in the published Beta 22 tag in the Cove repository. Editable SVG sources for the organization hero and Binance Studio card live in `design/`. The organization artwork uses the warm amber palette of the existing avatar.

The earlier composite Cove cover remains in `design/cove/index.html`. It pairs the original logo lockup with the unmodified synthetic research-reference capture from Cove release source `e73ce8e5b7d0796c3d4213cdb027384e7fa122bf` (`design/cove/workspace-beta8.png`). The `web-search` browser fixture uses an isolated Local Service, synthetic conversation and source data, and a loopback simulated Provider. It contains no personal history or live search credentials. The wave mark matches the identity introduced in Beta 2. The faint SVG water texture is reused from the [public Cove website asset](https://www.hicove.io/images/cove-water.svg). The self-hosted Geist font and its SIL Open Font License are included in `design/cove/`.

When using the composite cover again, render its 1200 × 630 PNG with `node design/cove/render.cjs` and update the version in both the cover source and `profile/README.md`. Keep artwork consistent with the application screenshots and published release.

Render SVG-based PNG files with a local SVG renderer after editing their source files. Export at the SVG's native dimensions and check all artwork at desktop and mobile widths, in both GitHub themes. Keep previews and reference images in the ignored `output/` directory.

## Review

Check that all image files exist, linked resources are public, and the profile renders in GitHub's light and dark themes. No application code or private project data belongs in this repository.

The Beta 4 cover used the actual Focus capture from UI commit `22441b6`, included in Beta 3 source `23503cd`, and updated its release badge and version. Set `COVE_BROWSER_BIN` to a local Chromium or Chrome executable when rendering without Playwright-managed browser downloads. Profile copy and links now cover message search, draft protection, comparison exports, and explicit beta-update checks.

The Beta 5 profile update uses the unmodified synthetic answer-workbench capture from Cove source `79fb542` in `design/cove/workspace-beta5.png`. The regenerated cover and profile describe published `0.1.0-beta.5`, with current download/upgrade links, side conversations, reviewed revisions, model selection, reasoning, local equations, and response details. Earlier Focus artwork retains its provenance above.

The Beta 7 profile update links to the published `0.1.0-beta.7` package and `hicove.io`, describes continuous debates, cited stage summaries, usage estimates and explicit budget controls, and includes schema 21 upgrade guidance. Public workflow, browser-demo, and starter-guide links lead to Cove Web. The browser demo uses sample answers; optional starter-key availability is shown on its guide. Earlier artwork remains in Git history.

The Beta 8 profile update links to the published `0.1.0-beta.8` package, introduces opt-in Web search, search connections and per-model limits, saved source references, external research data flows, and schema 22 upgrade guidance. The refreshed cover uses the release-source capture above. Existing Debate and other capabilities remain available.

The Beta 9 profile update links to the published `0.1.0-beta.9` package and introduces local Qwen chat, BGE document search, five English/Chinese speech bundles, sequential Debate reading, Projects, and schema 27 upgrade guidance. Its lead image is the unmodified `docs/images/local-speech-discover.jpg` capture from Cove source `169f8fb`, included in release source `cf05796`, linked through the immutable release tag. The image uses an isolated empty workspace with no credentials; models are uninstalled. The published package is Developer ID signed and Apple notarized, with a checksum and detached Sigstore verification files. Existing Binance Studio and community content are preserved.

The Beta 10 profile update links to published `0.1.0-beta.10` from source `22db7fa7f9a71518888fa2100fcf0348cdd45187`. It introduces the native macOS Quick Panel, optional Control-Option-Space shortcut, retained in-memory drafts, explicit browser handoff, partial-download recovery, local-search similarity controls, and local-generation feedback. The lead image is the original `docs/images/cove-quick-panel-compact.png` capture, recorded in `2a2642c` and included in the release. This AppKit/WebKit fixture uses temporary local storage and a simulated Provider; it contains no personal history or real keys. Images are linked through the immutable release tag. Beta 10 retains schema 27 from Beta 9. Existing product and community content are preserved.

The Beta 22 profile refresh introduces Ask Cove for Chrome and the Mini App ecosystem alongside local inference, macOS capture, model combinations, and their data destinations. The profile links to the Chrome Web Store listing and public setup documentation. The lead image is the existing `docs/images/model-comparison.webp` fixture included in release source `bb449260fd708b6456c3c4f605204a694744e9fc`. It was captured from the Cove Beta 3 Chat Surface and contains simulated replies and a synthetic prompt. See [Cove screenshot provenance](https://github.com/tokenfunplus/cove/blob/v0.1.0-beta.22/docs/images/README.md).
