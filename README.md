# Lumen

![Lumen 知野 brand banner with an illuminated knowledge map](docs/brand/lumen-banner-1140x200.png)

Lumen is an AI-native knowledge workspace for turning sources into reviewed claims, citations, wiki updates, and an evolving understanding map. It pairs the original Lumen product shell with a local Node backend that owns the workflow directly in this codebase.

## Demo

### Demo video

The demo video follows a question about AI self-awareness from the Atlas to the Wiki, adds a paper, and shows how the map's coverage changes. It also shows how the source inbox suggests where new material fits.

[![Frame from the prototype walkthrough showing the AI self-awareness map](docs/demo/prototype-walkthrough.jpg)](https://github.com/elaineyxu/Lumen/releases/download/prototype-demo/lumen-demo.mp4)

[Download the demo video (MP4, 120 MB)](https://github.com/elaineyxu/Lumen/releases/download/prototype-demo/lumen-demo.mp4)

### Screenshots

These prototype screenshots use a sample workspace about learning and memory. It shows how a source connects to a cited wiki article and a map of related concepts.

### Explore a question in the Understanding Map

The map starts with “How does the brain turn experience into memory?” It groups concepts such as the hippocampus and memory systems. The side panel shows the sample map’s progress and points to gaps to explore next.

![Understanding Map showing relationships between concepts in learning and memory](docs/demo/02-map-learning-memory.jpg)

### Read a synthesis and trace it back to a source

| Wiki | Sources |
| --- | --- |
| The article on the neural basis of learning and memory brings findings together and places citations next to the claims they support. | The voice memo “Memory Is a Reconstruction” links back to the wiki articles it informed and shows which concepts it touches in the map. |
| ![Wiki article on the neural basis of learning and memory with citations](docs/demo/01-wiki-neuroscience.jpg) | ![Source detail showing related wiki articles and map concepts](docs/demo/03-sources-evidence-chain.jpg) |

### Add material to the workspace

The prototype’s source picker shows where readers can bring in material such as links, papers, or personal notes. In the current app, compiling a source presents proposed claims, citations, and wiki and map updates for review before they are applied.

![Add Source dialog with options for links, papers, and notes](docs/demo/04-add-source-picker.jpg)

<details>
<summary>See the workspace overview</summary>

The prototype home page shows recent maps, the number of sources and concepts, and open questions across the workspace.

![Workspace overview with recent maps and open questions](docs/demo/05-workspace-overview.jpg)

</details>

### Try it locally

From the repository root, with Node.js installed:

```bash
node server/index.js
```

Open [the guided demo](http://127.0.0.1:8787/?onboarding=1). Explore its map, wiki articles, and sources without an API key. To compile a new source or generate a new map, follow [LLM Setup](#llm-setup).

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
