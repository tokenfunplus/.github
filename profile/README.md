<p align="center">
  <img src="https://raw.githubusercontent.com/tokenfunplus/.github/main/profile/assets/hero.png" width="100%" alt="TokenFunPlus — where tokens meet ideas. AI tools, apps, and experiments.">
</p>

<p align="center">
  <a href="https://tokenfunplus.github.io/"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="#what-were-building"><b>Our projects</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/tokenfunplus/cove/releases/tag/v0.1.0-beta.10"><b>Download Cove</b></a> &nbsp;·&nbsp;
  <a href="#build-with-us"><b>Build with us</b></a>
</p>

**We build AI tools and applications that turn ideas into everyday experiences.** Our current focus is Cove, a local-first AI chat app for Mac. Along the way, we make smaller tools for more personal, useful workspaces.

## What we're building

### Cove

**AI chat for Mac · Public beta**

<p><a href="https://www.hicove.io/"><img src="https://raw.githubusercontent.com/tokenfunplus/cove/v0.1.0-beta.10/docs/images/cove-quick-panel-compact.png" width="100%" alt="The native Cove Quick Panel at compact size, with its composer focused and a synthetic Demo Provider selected."></a></p>

A short task, one shortcut away. Open Cove's Quick Panel, ask a question, and continue the saved conversation in your browser when you need more room. Local models, saved sources, speech, and Projects remain part of the workspace.

**New in Beta 10:**

- **Open the Quick Panel.** Choose Open Quick Panel from the menu bar, or enable Quick Panel Shortcut in Launcher Settings and press **Control-Option-Space**. Type, paste text, or drop a supported file; the window grows with your draft and answer.
- **Keep your place.** Pin the panel nearby, or press Escape to hide it with unsent text and attachments retained in memory. Scroll up to hold your reading position. After the response settles, **Continue in Cove** opens the saved conversation in your browser; unsent follow-up text stays in the panel.
- **Recover local downloads.** Retry interrupted inference and speech downloads from validated partial files. The complete artifact still passes its pinned SHA-256 check before installation.
- **See local work clearly.** Document search groups overlapping matches by original section and adds an optional similarity filter. Local chat shows waiting, preparation, and generation status; context review displays the effective local output budget. Similarity is a ranking cutoff, not a confidence score.

Integrated Qwen chat models, BGE search over selected documents, five English/Chinese speech bundles, and Projects remain available. Only on this Mac rejects remote chat targets and suppresses Web research. Installation needs internet access and additional space; installed local processing has no cloud fallback. Small-model answers remain experimental.

Model comparison, optional Web research with saved sources, continuous debates and cited summaries, four workspace skins, and the answer workbench remain available. New conversations start with Web search off. Working Drafts stay in window memory; download important drafts as Markdown.

Conversation history and source snapshots stay on your Mac and are unencrypted on disk. A chosen cloud Provider receives the prompt and selected context. Search queries go to the configured search service and page reads contact source websites, outside NearAI encrypted inference. Local processing is separate from NearAI verification. See the [privacy and trust model](https://github.com/tokenfunplus/cove/blob/main/docs/privacy.md).

**0.1.0-beta.10 · Apple Silicon · macOS 13+**  
Local inference and speech require **macOS 13.3+**. The Mac app needs no Cove account; local models need no Provider Key.

[**Explore Cove ↗**](https://www.hicove.io/) &nbsp;·&nbsp; [**Download beta ↓**](https://github.com/tokenfunplus/cove/releases/download/v0.1.0-beta.10/Cove-0.1.0-beta.10-arm64.dmg) &nbsp;·&nbsp; [**Source code ↗**](https://github.com/tokenfunplus/cove)

The published app and DMG are Developer ID signed, notarized, and stapled, and passed Gatekeeper assessment. See the [Beta 10 release notes and checksums](https://github.com/tokenfunplus/cove/releases/tag/v0.1.0-beta.10) for verification files. Beta 10 keeps Beta 9's schema 27; Beta 8 and older builds cannot open it. Quit Cove and back up its data directory before upgrading if you need a rollback path. Keychain credentials are separate. Find prereleases under **Check for Updates > Check Beta Releases…** in the Cove menu.

### Binance Studio

**Browser extension · Public**

<p><a href="https://tokenfunplus.github.io/binance-studio/"><img src="https://raw.githubusercontent.com/tokenfunplus/.github/main/profile/assets/binance-studio.png" width="760" alt="Binance Studio — themes, layouts, and price effects for Chrome and Edge. Public source available."></a></p>

Personalize Binance Global with themes, layouts, and price effects. A Chrome / Edge extension; no API key required.

[**Explore Binance Studio ↗**](https://tokenfunplus.github.io/binance-studio/) &nbsp;·&nbsp; [**Source code ↗**](https://github.com/tokenfunplus/binance-theme)

## Find your starting point

| I want to… | Start here |
| :--- | :--- |
| Try Cove on my Mac | [Download the public beta](https://github.com/tokenfunplus/cove/releases/tag/v0.1.0-beta.10) · Apple Silicon, macOS 13+ |
| Open a short task from any app | [Quick Panel setup, shortcut, and browser handoff](https://github.com/tokenfunplus/cove/blob/v0.1.0-beta.10/docs/user-guide.md#use-the-quick-panel) |
| See Cove in action | [Explore local models, Projects, speech, and more](https://www.hicove.io/examples) · [Try the browser demo](https://www.hicove.io/app) with sample workflows |
| Install local chat, search, or speech | [Local model catalog](https://github.com/tokenfunplus/cove/blob/main/docs/local-model-catalog.md) · [Speech guide](https://github.com/tokenfunplus/cove/blob/main/docs/local-speech.md) |
| Reuse context across conversations | [Projects and independent context snapshots](https://github.com/tokenfunplus/cove/blob/main/docs/user-guide.md#reuse-project-background) |
| Get started or explore the starter-key offer | [Cove setup and NEAR AI starter guide](https://www.hicove.io/starter) |
| Research a question with sources | [Web search and saved evidence](https://github.com/tokenfunplus/cove/blob/main/docs/user-guide.md#let-a-model-search-the-web) |
| Learn Cove or configure a debate | [User guide](https://github.com/tokenfunplus/cove/blob/main/docs/user-guide.md) · [Debate, summaries, budgets, and pacing](https://github.com/tokenfunplus/cove/blob/main/docs/debate.md) |
| Customize my Binance workspace | [Binance Studio installation guide](https://tokenfunplus.github.io/binance-studio/#install) |
| Explore what's open | [Browse our public repositories](https://github.com/orgs/tokenfunplus/repositories?type=public) |
| Report a bug or suggest an improvement | [Cove issues](https://github.com/tokenfunplus/cove/issues) · [Binance Studio issues](https://github.com/tokenfunplus/binance-theme/issues) |

## Build with us

Have an idea, found a rough edge, or made something better? Open an issue or pull request in the relevant repository. Start with the contribution guide for [Cove](https://github.com/tokenfunplus/cove/blob/main/CONTRIBUTING.md) or [Binance Studio](https://github.com/tokenfunplus/binance-theme/blob/main/CONTRIBUTING.md).

For Cove setup questions and community conversation, join the [Cove Discord](https://discord.gg/7jdddhG8ZG).

<sub>Binance Studio is an independent community project and is not affiliated with Binance.</sub>

---

<p align="center"><b>where tokens meet ideas.</b><br><sub>TokenFunPlus</sub></p>

