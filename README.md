<p align="center">
  <a href="https://leducisme.cv">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <img alt="Lê Đức — Software Developer" src="./assets/banner-light.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://leducisme.cv">Portfolio</a> ·
  <a href="https://leducisme.cv/en/cv">CV</a> ·
  <a href="mailto:contact@leducisme.cv">contact@leducisme.cv</a>
</p>

---

Systems &amp; local-first software engineer in Da Nang, Vietnam. Building native Rust/Tauri v2 desktop apps, Android/Vulkan/C++20 runtime optimizations, Python AI media pipelines, and offline-first web software.

## Open-Source &amp; Upstream Work

| Project | Contribution | Stack | Status |
|---|---|---|---|
| **[`openai/codex-security`](https://github.com/openai/codex-security)** | [PR #4385](https://github.com/openai/codex-security/pull/4385) (`1dcffc926`) — Add `Maven` version comparator to `releaseOrder` for OSV `versions` lists (`1.2` vs `1.2.Final`) | `TypeScript · Security` | Merged |
| **[`HuhDept/WinRust`](https://github.com/HuhDept/WinRust)** | [PR #3691](https://github.com/HuhDept/WinRust/pull/3691) (`fc53e09f1`), [PR #3348](https://github.com/HuhDept/WinRust/pull/3348) (`1606eb4e2`) &amp; [PR #3349](https://github.com/HuhDept/WinRust/pull/3349) (`5e6641c6e`) — Escape closed Task Scheduler job when UAC is off (`#3662`), keep empty `rust-search` journal until cleanup finishes (`#3315`) &amp; seed `plugins.txt` before advancing `version.txt` (`#3314`) | `Rust · Windows` | Merged |
| **[`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles)** | [PR #6266](https://github.com/gelenmedya/rustyfiles/pull/6266) — Repair stale Store app pins across both dock islands after updates (`#6251`) | `Rust · Win32` | Merged |
| **[`microsoft/apm`](https://github.com/microsoft/apm)** | [PR #8022](https://github.com/microsoft/apm/pull/8022) — Tighten warning assertions in unit compile tests (`#3450`) | `Python · Tests` | Merged |
| **[`tiann/iDroid`](https://github.com/tiann/iDroid)** | [PR #5134](https://github.com/tiann/iDroid/pull/5134) (`d2c242ae`), [PR #5203](https://github.com/tiann/iDroid/pull/5203) (`a3f0a111c`) &amp; [PR #5130](https://github.com/tiann/iDroid/pull/5130) (`9f466323f`) — Harden `PackageDownload`/`SileoDownload` listing parsing &amp; resized cache re-fetch, deduplicate `TvRemote` release usages on device removal &amp; fix `GuestAirDrop` failed-take cleanup | `Java · Android` | Merged |
| **[`tiann/iDroid`](https://github.com/tiann/iDroid)** | [PR #5132](https://github.com/tiann/iDroid/pull/5132) — Enforce matching Report IDs and widen HID range math in `kernel/carplay_touch.h` | `C++20 · HID` | Merged |
| **[`tiann/iDroid`](https://github.com/tiann/iDroid)** | [PR #5013](https://github.com/tiann/iDroid/pull/5013) — Enforce cache-directory boundary for WebKit blob aliases (cache-accounting fix) | `C++20 · Security` | Merged |
| **[`tiann/iDroid`](https://github.com/tiann/iDroid)** | [PR #4727](https://github.com/tiann/iDroid/pull/4727) — Host kernel battery regression suite (`tests/host/batterytest.cpp`: shared-memory state, packed 84-byte notifications, dead-client pruning, `fork()` isolation) | `C++20 · POSIX` | Merged |
| **[`tiann/iDroid`](https://github.com/tiann/iDroid)** | Real-iOS SM8850 / Adreno 840 benchmarks &amp; triage on [#4001](https://github.com/tiann/iDroid/pull/4001#issuecomment-7994263159), [#4671](https://github.com/tiann/iDroid/pull/4671#issuecomment-8027205269), and [#4620](https://github.com/tiann/iDroid/issues/4620#issuecomment-8027205932) | `Vulkan · Android` | Benchmarks |
| **[`leduc2404/iDroid`](https://github.com/leduc2404/iDroid/tree/opt/sm8850)** | SM8850 / Adreno 840 optimization fork: zero-copy `/dev/dma_heap/system` dma-buf (`rt-imports-refused`: 100% → 0%) and `RB_DISABLE_GPU=0` | `C++20 · Rust · Turnip` | Fork |
| **Maintainer** | Reviewing &amp; merging community PRs across [`Lumen`](https://github.com/leduc2404/lumen-ebook/pull/11) and [`Quitz`](https://github.com/leduc2404/quitz/pull/17) ([`#14`](https://github.com/leduc2404/quitz/pull/14), [`#17`](https://github.com/leduc2404/quitz/pull/17)) | `TypeScript · PWA` | Active |

## Selected Projects

| Project | Focus | Stack | Live |
|---|---|---|---|
| **[Keepframe](https://github.com/leduc2404/keepframe)** | Native desktop client &amp; pinned widget for Windows &amp; Linux (Win32 `HWND_BOTTOM`, pure-Rust BYOK APK extractor, 5-layer SDK) | `Tauri v2 · Rust · React 19` | [Release v2.2.0](https://github.com/leduc2404/keepframe/releases/latest) |
| **[Lumen](https://github.com/leduc2404/lumen-ebook)** | Local-first 15-format ebook &amp; PDF reader PWA (17 Dexie tables, SHA-256 sync, FSRS review, BYOK AI) | `TypeScript · React · Dexie` | [leducisme.cv/lumen](https://leducisme.cv/lumen/) |
| **[IG Archive Studio](https://github.com/leduc2404/ig-archive-studio)** | Dual-runtime Instagram archive viewer with SQLite WASM + OPFS FTS5 trigram search &amp; Node.js mode | `JavaScript · SQLite WASM · OPFS` | [leducisme.cv/ins-json](https://leducisme.cv/ins-json/) |
| **[Quitz](https://github.com/leduc2404/quitz)** | Offline-first quiz PWA with multi-schema JSON import, Leitner SRS &amp; URL-compressed sharing | `JavaScript · Vite · PWA` | [leducisme.cv/quitz](https://leducisme.cv/quitz/) |
| **[Video Automation Studio](https://github.com/leduc2404/video-automation)** | 8-stage parallel AI video localisation &amp; OCR subtitle-masking pipeline with Remotion 4, React 19 UI &amp; Telegram bot | `Python · React 19 · Remotion 4` | [Case study](https://leducisme.cv/en/work/video-automation) |
| **[Pham Land](https://github.com/leduc2404/pham-land)** | Production real estate portal with Next.js SSR, structured search &amp; Firestore | `TypeScript · Next.js · Firebase` | [bdsphamland.com](https://www.bdsphamland.com) |

## Technical Stack

| Domain | Primary Technologies |
|---|---|
| **Systems &amp; Native** | `Rust`, `C++20`, `Vulkan / Turnip`, `Tauri v2`, `Win32 API`, `Android NDK / ADB` |
| **Local-First &amp; PWA** | `IndexedDB / Dexie`, `SQLite WASM`, `OPFS`, `FTS5`, `Service Workers`, `PDF.js` |
| **Web &amp; Runtime** | `TypeScript`, `React 19`, `Next.js`, `Vite`, `Node.js (node:sqlite, node:test)`, `Vercel Edge` |
| **Automation &amp; AI** | `Python`, `SQLite WAL`, `Gemini / OpenAI APIs`, `FFmpeg`, `Remotion 4` |
| **Data &amp; Cloud** | `Firebase / Firestore`, `Supabase`, `Tailwind CSS` |

## Contribution Graph

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/leduc2404/leduc2404/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/leduc2404/leduc2404/output/snake-light.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/leduc2404/leduc2404/output/snake-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <sub>Da Nang, Vietnam · 16.0544° N, 108.2022° E · <a href="mailto:contact@leducisme.cv">contact@leducisme.cv</a></sub>
</p>
