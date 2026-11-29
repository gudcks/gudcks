<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img src="assets/hero-dark.svg" width="100%" alt="Chan / yuhyeongchan — Backend & AI Systems Engineer (@gudcks): Java / Spring, AI Runtime, Cloud & Distributed Systems" />
  </picture>
</p>

## Selected Impact

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/impact-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/impact-light.svg" />
    <img src="assets/impact-dark.svg" width="100%" alt="Selected Impact: 50K messages queue preparation reduced from 2 hours to 1 minute, ~40/sec email delivery throughput with Amazon SES, and 10s to 1s Java Lambda cold start with SnapStart" />
  </picture>
</p>

## AI Evaluation Workflow

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ai-evaluation-pipeline.gif" />
    <source media="(prefers-color-scheme: light)" srcset="assets/ai-evaluation-pipeline-light.svg" />
    <img src="assets/ai-evaluation-pipeline.gif" width="100%" alt="Animated diagram of an AI evaluation pipeline from request through durable queue and AI runtime to result" />
  </picture>
</p>

<p align="center">
  <sub>Request ingestion → durable queue buffering → AI runtime evaluation → persisted result</sub>
</p>

## What I Build

- **AI Evaluation & Interview Systems** — LLM pipelines, durable job processing, and multi-tenant data workflows.
- **Event-Driven Cloud Backends** — Distributed services and GitOps delivery across AWS, Kubernetes, Kafka, and Argo CD.
- **Applied AI Runtime** — Production integrations with Spring AI, LangChain4j, OpenAI models, and STT / TTS pipelines.
- **Local-First & Native Tooling** — Desktop utilities, browser extensions, and native macOS integrations.
- **Systems & Open Source** — Upstream fixes across Rust, Java/Gradle IDE tooling, SQL parsers, process memory access, and macOS builds.

## Open Source Contributions

**12 upstream contributions merged across 10 open-source projects**, verified on November 29, 2026. Eleven PRs were merged directly; one contribution was carried into a maintainer's replacement PR with original commit authorship preserved. Merge dates below use Korea Standard Time (UTC+9).

| Project | Contribution | Merged (KST) | Upstream PR |
| --- | --- | --- | --- |
| [OpenIDEA](https://github.com/l0ng-ai/openidea) | Added an opt-in preference to share one JDT LS instance across local Java builds in a project window, retiring old servers and replaying open documents while keeping module-scoped classpaths and launch configs. | 2026&#8209;11&#8209;09 | [#2272](https://github.com/l0ng-ai/openidea/pull/2272) |
| [OpenIDEA](https://github.com/l0ng-ai/openidea) | Added Link Gradle Projects and unlink/reload actions so a single project window can manage multiple independent Gradle builds with isolated wrappers, environments, and sync caches. | 2026&#8209;11&#8209;05 | [#1413](https://github.com/l0ng-ai/openidea/pull/1413) |
| [LiveKit Agents](https://github.com/livekit/agents) | Prevented VAD streams from terminating after speech-buffer shrinkage by clamping the write cursor in the built-in VAD and Silero plugin, with regression coverage for buffer resizing. | 2026&#8209;10&#8209;12 | [#7566](https://github.com/livekit/agents/pull/7566) |
| [JSqlParser](https://github.com/JSQLParser/JSqlParser) | Preserved individually quoted parts of qualified column names, including quoted dots and escaped delimiters, while retaining BigQuery namespace behavior. | 2026&#8209;10&#8209;01 | [#2735](https://github.com/JSQLParser/JSqlParser/pull/2735) |
| [bot-signal](https://github.com/okasi/bot-signal) | Corrected closed pointer paths being classified as linear movement without changing scoring weights or thresholds. | 2026&#8209;10&#8209;01 | [#10](https://github.com/okasi/bot-signal/pull/10) |
| [go-mysql-server](https://github.com/dolthub/go-mysql-server) | Contributed a fix to recompute stored generated columns and their dependents after definition changes. Original commit authorship was preserved in a maintainer's replacement PR with follow-up fixes. | 2026&#8209;10&#8209;01 | [#3865](https://github.com/dolthub/go-mysql-server/pull/3865) → merged [#3959](https://github.com/dolthub/go-mysql-server/pull/3959) |
| [VHS](https://github.com/charmbracelet/vhs) | Fixed missing GIF output after recording and propagated encoder errors to callers. Released in [v0.12.1](https://github.com/charmbracelet/vhs/releases/tag/v0.12.1). | 2026&#8209;09&#8209;24 | [#788](https://github.com/charmbracelet/vhs/pull/788) |
| [FileBrowser](https://github.com/gtsteffaniak/filebrowser) | Prevented active parallel uploads from being interrupted by per-file inactivity timeouts. Released in [v2.0.7-beta](https://github.com/gtsteffaniak/filebrowser/releases/tag/v2.0.7-beta). | 2026&#8209;09&#8209;13 | [#2950](https://github.com/gtsteffaniak/filebrowser/pull/2950) |
| [chzzk-plus](https://github.com/kyechan99/chzzk-plus) | Restored hover previews after wide-screen mode replaces the sidebar, preserving preview pinning and cleanup behavior. | 2026&#8209;09&#8209;12 | [#107](https://github.com/kyechan99/chzzk-plus/pull/107) |
| [CXX](https://github.com/dtolnay/cxx) | Allowed `cxx-build` to complete when the optional shared-header directory is unwritable, while preserving required local-header errors. Released in [1.0.202](https://github.com/dtolnay/cxx/releases/tag/1.0.202). | 2026&#8209;09&#8209;12 | [#1760](https://github.com/dtolnay/cxx/pull/1760) |
| [Wuma Tracker](https://github.com/wuwamoe/wuma-tracker) | Corrected macOS CI configuration for universal DMG builds with ad-hoc signing and disabled updater artifacts for that job. | 2026&#8209;06&#8209;06 | [#7](https://github.com/wuwamoe/wuma-tracker/pull/7) |
| [Wuma Tracker](https://github.com/wuwamoe/wuma-tracker) | Added native macOS tracking through Mach process-memory APIs and a shared Windows/macOS process abstraction. | 2026&#8209;06&#8209;01 | [#6](https://github.com/wuwamoe/wuma-tracker/pull/6) |

## Tech Stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/stack-light.svg" />
    <img src="assets/stack-dark.svg" width="100%" alt="Tech Stack: Backend & APIs, AI Runtime, Data & Messaging, Cloud & Delivery, and Systems & OSS" />
  </picture>
</p>

---

<p align="center">
  <strong>Connect</strong> · <a href="https://github.com/gudcks">GitHub (@gudcks)</a> · <a href="https://velog.io/@gudcks0305">Velog (@gudcks0305)</a>
</p>
