<p align="center">
  <img src="https://raw.githubusercontent.com/tokenfunplus/.github/main/profile/assets/hero.png" width="100%" alt="TokenFunPlus — where tokens meet ideas. AI tools, apps, and experiments.">
</p>

<p align="center">
  <a href="https://tokenfunplus.github.io/"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="#what-were-building"><b>Our projects</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/tokenfunplus/cove/releases/tag/v0.1.0-beta.9"><b>Download Cove</b></a> &nbsp;·&nbsp;
  <a href="#build-with-us"><b>Build with us</b></a>
</p>

**We build AI tools and applications that turn ideas into everyday experiences.** Our current focus is Cove, a local-first AI chat app for Mac. Along the way, we make smaller tools for more personal, useful workspaces.

## What we're building

### Cove

**AI chat for Mac · Public beta**

<p><a href="https://www.hicove.io/"><img src="https://raw.githubusercontent.com/tokenfunplus/cove/v0.1.0-beta.9/docs/images/local-speech-discover.jpg" width="100%" alt="Cove On this Mac > Discover, showing managed local speech downloads in an isolated workspace. No personal history or credentials."></a></p>

Local models, saved sources, and reusable project context, in one Mac workspace. Choose local chat or a configured Provider, compare answers, research a question, and review revisions in the answer workbench.

**New in Beta 9:**

- **Chat and search on this Mac.** Download integrated Qwen chat models and BGE document search. Select documents, inspect original sections, and attach chosen results. **Only on this Mac** rejects remote chat targets and suppresses Web research. Small-model answers remain experimental.
- **Listen in English or Chinese.** Choose from five local speech bundles, read saved answers or selected passages, and export a WAV. Debate can read new participant turns sequentially; listening and generation have separate pause controls.
- **Give Projects a shared starting point.** Reuse instructions, background, and selected files or webpages. Choose **Always include** or **Search when needed** for each material. Every turn retains its own Project context snapshot for comparisons, retries, and branches.
- **Install what you choose.** Discover separates integrated downloads from explore-only references. Downloads verify pinned file sizes and SHA-256 hashes. Installation needs internet access; installed inference, search, and speech have no cloud fallback and need additional disk space and working memory.

Opt-in Web research, continuous debates, cited stage summaries, budget controls, model comparison, file chat, four workspace skins, and the answer workbench remain available. New conversations start with Web search off. Working Drafts stay in window memory; download important drafts as Markdown.

Conversation history and source snapshots stay on your Mac and are unencrypted on disk. Local processing runs on the Mac; a chosen cloud Provider receives the prompt and selected context. Search queries go to the configured search service and page reads contact source websites, outside NearAI encrypted inference. Local processing is separate from NearAI verification. See the [privacy and trust model](https://github.com/tokenfunplus/cove/blob/main/docs/privacy.md).

**0.1.0-beta.9 · Apple Silicon · macOS 13+**  
Local inference and speech require **macOS 13.3+**. The Mac app needs no Cove account; local models need no Provider Key.

[**Explore Cove ↗**](https://www.hicove.io/) &nbsp;·&nbsp; [**Download beta ↓**](https://github.com/tokenfunplus/cove/releases/download/v0.1.0-beta.9/Cove-0.1.0-beta.9-arm64.dmg) &nbsp;·&nbsp; [**Source code ↗**](https://github.com/tokenfunplus/cove)

The published DMG is Developer ID signed and Apple notarized, with detached verification files. See the [Beta 9 release notes and checksums](https://github.com/tokenfunplus/cove/releases/tag/v0.1.0-beta.9) for the package's signing, notarization, and detached verification evidence. Beta 9 upgrades beta.8 schema 22 through schema 27; older builds cannot open the upgraded database. Quit Cove and back up its data directory before upgrading if you need a rollback path. Keychain credentials are separate.

### Binance Studio

**Browser extension · Public**

<p><a href="https://tokenfunplus.github.io/binance-studio/"><img src="https://raw.githubusercontent.com/tokenfunplus/.github/main/profile/assets/binance-studio.png" width="760" alt="Binance Studio — themes, layouts, and price effects for Chrome and Edge. Public source available."></a></p>

Personalize Binance Global with themes, layouts, and price effects. A Chrome / Edge extension; no API key required.

[**Explore Binance Studio ↗**](https://tokenfunplus.github.io/binance-studio/) &nbsp;·&nbsp; [**Source code ↗**](https://github.com/tokenfunplus/binance-theme)

## Find your starting point

| I want to… | Start here |
| :--- | :--- |
| Try Cove on my Mac | [Download the public beta](https://github.com/tokenfunplus/cove/releases/tag/v0.1.0-beta.9) · Apple Silicon, macOS 13+ |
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

