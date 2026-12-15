![Lumen 知野 brand banner with an illuminated knowledge map](docs/brand/lumen-banner-1140x200.png)

# Lumen

[简体中文](#简体中文) · [English](#english) · [Preview Release](https://github.com/elaineyxu/Lumen/releases/tag/v0.1.0-preview.1)

## 简体中文

Lumen 知野是一个 AI 知识工作区。把论文、链接和笔记整理成带引用的 Wiki，再用理解图谱看清概念之间的关系，以及哪些问题还缺证据。

### 使用演示

视频从「AI 有自我意识吗？」出发，展示怎样从理解图谱进入 Wiki、加入一篇论文，再回到图谱看覆盖范围的变化。

[![Lumen 演示视频封面，展示 AI 自我意识图谱](docs/demo/prototype-walkthrough.jpg)](https://elaineyxu.github.io/Lumen/)

[在线播放（中文字幕）](https://elaineyxu.github.io/Lumen/)

### 用图谱探索问题

「学习与记忆」示例从「大脑如何把经验转化为记忆？」出发，把海马体、记忆系统等概念放在一张图上。右侧显示已覆盖的概念和下一步可以探索的问题。

![学习与记忆的理解图谱](docs/demo/02-map-learning-memory.jpg)

### 从 Wiki 回到证据

| 百科 | 来源 |
| --- | --- |
| 「学习与记忆的神经基础」把多份资料整合成一篇文章，并在相关论点旁标出引用。 | 从语音备忘「记忆是一种重建」可以回到引用它的条目，也能看到它关联的图谱概念。 |
| ![带引用的 Wiki 条目](docs/demo/01-wiki-neuroscience.jpg) | ![来源详情及其关联的条目和图谱概念](docs/demo/03-sources-evidence-chain.jpg) |

### 添加资料

添加来源后，Lumen 会提出论点、引用、Wiki 修订和图谱更新，确认后才应用到工作区。

![添加资料的来源类型选择](docs/demo/04-add-source-picker.jpg)

### 工作区概览

首页显示最近的图谱、资料与概念数量，以及还没有解决的问题。

![工作区首页的最近图谱和统计](docs/demo/05-workspace-overview.jpg)

### 本地体验

这是早期预览版。安装 Node.js 18 或更高版本，从 [Preview Release](https://github.com/elaineyxu/Lumen/releases/tag/v0.1.0-preview.1) 下载源码包并解压，在项目目录运行：

```bash
node server/index.js
```

打开[引导演示](http://127.0.0.1:8787/?onboarding=1)，可免 API key 浏览示例图谱、Wiki 和来源。浏览器需要联网加载前端依赖。要编纂新资料或生成新图谱，按 [LLM 配置](#llm-setup) 设置自己的 API key。数据保存在本机；这是单机预览版。

## English

Lumen is an AI-native knowledge workspace for turning sources into reviewed claims, citations, wiki updates, and an evolving understanding map. It pairs the original Lumen product shell with a local Node backend that owns the workflow directly in this codebase.

## Demo

Follow a question about AI self-awareness from the Atlas to the Wiki, then add a paper and see how the map’s coverage changes. The source inbox shows where new material fits.

[![Frame from the prototype walkthrough showing the AI self-awareness map](docs/demo/prototype-walkthrough.jpg)](https://elaineyxu.github.io/Lumen/)

[Watch the video](https://elaineyxu.github.io/Lumen/)

### Explore a question in the Understanding Map

In the learning and memory example, the map starts with “How does the brain turn experience into memory?” It groups concepts such as the hippocampus and memory systems. The side panel shows the sample map’s progress and points to gaps to explore next.

![Understanding Map showing relationships between concepts in learning and memory](docs/demo/02-map-learning-memory.jpg)

### Read a synthesis and trace it back to a source

| Wiki | Sources |
| --- | --- |
| The article on the neural basis of learning and memory brings findings together and places citations next to the claims they support. | The voice memo “Memory Is a Reconstruction” links back to the wiki articles it informed and shows which concepts it touches in the map. |
| ![Wiki article on the neural basis of learning and memory with citations](docs/demo/01-wiki-neuroscience.jpg) | ![Source detail showing related wiki articles and map concepts](docs/demo/03-sources-evidence-chain.jpg) |

### Add material to the workspace

The prototype’s source picker shows where readers can bring in material such as links, papers, or personal notes. In the current app, compiling a source presents proposed claims, citations, and wiki and map updates for review before they are applied.

![Add Source dialog with options for links, papers, and notes](docs/demo/04-add-source-picker.jpg)

### Workspace overview

The prototype home page shows recent maps, the number of sources and concepts, and open questions across the workspace.

![Workspace overview with recent maps and open questions](docs/demo/05-workspace-overview.jpg)

### Try it locally

This is an early, single-user preview. Download and unzip the source package from the [Preview Release](https://github.com/elaineyxu/Lumen/releases/tag/v0.1.0-preview.1). With Node.js 18 or later, run this from the extracted project directory:

```bash
node server/index.js
```

Open [the guided demo](http://127.0.0.1:8787/?onboarding=1). Explore its map, wiki articles, and sources without an API key. The browser needs internet access to load the frontend dependencies. To compile a new source or generate a new map, follow [LLM Setup](#llm-setup).

Open [the workspace](http://127.0.0.1:8787/) to start with an empty workspace.

What Lumen includes:

- Original Lumen visual system and navigation.
- Formal workspace defaults to empty data.
- One onboarding/demo seed is available through `?onboarding=1` or `?demo=1`.
- Original Add Source modal, connected to the backend through `window.LumenWorkflow.compileSource(...)`.
- Internal workflow modules in `server/workflow/`: input, parser, chunking, extraction, source linking, wiki generation, map updating, AI review, and confirmed database persistence.
- Local backend in `server/`, with workspace, inbox, map, settings, compile, review/apply, and knowledge database APIs.
- `lumen.compile.v1` output schema validation.
- Review preview inside the original compile result modal.
- Add Source now has a proposal review gate: claims/citations, wiki proposals, map updates, and AI reviewer feedback are shown before the user confirms.
- Wiki pages also render matching proposals inline as colored insertion blocks, so pending and accepted changes can be reviewed in article context.
- Map illumination after accepting the compile result, persisted in `.data/app-state.json`.
- Accepted workflow artifacts are persisted in `.data/knowledge-db.json`; pending proposals stay in compile runs until the user confirms.
- Quick Capture, Inbox digest/dismiss, Create Map, Settings save, and Add Source apply actions are connected to `/api/*`.

## AI Workflow

`POST /api/compile` runs the internal workflow by default:

```text
upload/input
  -> parser
  -> chunking
  -> LLM extraction
  -> knowledge graph
  -> source linker
  -> wiki generator
  -> map updater
  -> AI reviewer
  -> proposal review
  -> user confirms
  -> database
```

The normal endpoint is AI-native: without an API key, source compile and question-to-map creation return configuration errors. Deterministic proposal generation exists only in the test suite.

The compile path uses the internal Lumen workflow and requires an LLM API key. Deterministic proposals are isolated to test fixtures and are not exposed through the product API.

`POST /api/maps` also uses the internal AI workflow. A user question is sent to `server/workflow/mapSeeder.js`, which returns a bounded seeded knowledge graph with title, domain, clusters, nodes, and links. This route requires the same API key and rejects invalid LLM output instead of creating a placeholder map.

## LLM Setup

The workflow calls OpenAI through the Responses API. If no key is configured, Lumen will not compile sources in Backend mode; this product is AI-native, so local rules are only an internal engineering fallback and test harness.

Server environment:

```bash
export OPENAI_API_KEY=sk-...
node server/index.js
```

Optional overrides:

```bash
export LUMEN_LLM_API_KEY=sk-...
export LUMEN_LLM_ENDPOINT=https://api.openai.com/v1/responses
```

Settings page:

- Provider: `OpenAI Responses API`
- API key: save once and Lumen routes all workflow stages internally.

Internal model routing:

- `sourceParser`: small model, cleans source text and metadata.
- `chunking`: small model, adds chunk summaries/tags without rewriting evidence text.
- `extraction`: stronger model, extracts claims, concepts, and source summary.
- `wiki`: stronger model, compiles wiki patches and open questions.
- `knowledgeGraph`: stronger model, creates concept relations for the graph.
- `sourceLinker`: small model recommends supporting chunks; code still creates citations.
- `mapUpdater`: fast model writes map update reasons and conservative deltas.
- `feedback`: small model creates review notes and next actions.

## Local API

The frontend buttons are wired to these local endpoints:

- `GET /api/workspace`
- `GET /api/knowledge`
- `POST /api/maps`
- `POST /api/inbox`
- `POST /api/inbox/:id/digest`
- `DELETE /api/inbox/:id`
- `POST /api/compile`
- `GET /api/compile-runs`
- `POST /api/reviews/:runId/apply`
- `GET /api/settings/ai`
- `POST /api/settings/ai`

## Data Policy

The formal app should not start with mock knowledge. `app/data.js` keeps one optional onboarding seed under `window.LUMEN_ONBOARDING_DATA`; default `window.LUMEN_DATA` is empty.

The core product structure begins at:

- `POST /api/compile`
- `POST /api/reviews/:runId/apply`
- `server/workflow/index.js`
- `server/schema.js`
- `server/store.js`

Future production work: replace JSON file persistence with Postgres/Supabase tables while keeping the same workflow module boundaries.

## License

Lumen is licensed under the [MIT License](LICENSE).
