# A private AI cluster, built in the open

<a href="https://lounge.ai/@blantz777"><img src="https://lounge.ai/api/badge/blantz777" alt="Brian Lantz on AI Lounge" height="28"></a>

I build and run a **private AI cluster at home**: a set of Java and Python services that put local
and cloud language models behind one API, add retrieval over my own documents, and give coding
agents (like Claude Code) tools to work with. Everything here is written to production standards:
tests, coverage and mutation gates, static analysis, nightly vulnerability scans, and safe deploys
with automatic rollback.

The source of truth is a self-hosted [Forgejo](https://forgejo.org) server with its own CI; the
repositories below are mirrors of its `master` branches.

## How the pieces fit

```mermaid
flowchart LR
    clients["AI clients<br/>Claude Code · Gemini CLI · chat apps"]
    spock["spock<br/>chat web app"]
    mealie["mealie-helper<br/>recipe helper"]
    music["music-maker<br/>songs, covers, slideshows"]
    poster["poster-maker<br/>posters and more from photos"]
    maze["maze-maker<br/>mazes, no model needed"]
    words["word-search<br/>word searches from the documents"]
    bible["bible<br/>verse of the day, search"]
    spot["spot-the-difference<br/>a painted puzzle a day"]
    router["ai-router<br/>one API, many models"]
    agent["git-agent<br/>coding agent"]
    sample["mcpsample<br/>reference MCP server"]
    ingest["ingest-watcher<br/>RAG ingestion"]
    qdrant[("Qdrant<br/>vector store")]
    reranker["reranker<br/>rerank + embed"]
    models["Local models (Ollama)<br/>+ cloud APIs"]
    acestep["ACE-Step<br/>music model"]
    art["Z-Image · Qwen-Image · FLUX.2 klein<br/>picture models"]

    clients -- "OpenAI · Anthropic · Ollama · Gemini APIs" --> router
    spock --> router
    mealie --> router
    music --> router
    poster --> router
    spot --> router
    clients -- MCP --> agent
    router -- MCP --> sample
    router -- MCP --> agent
    router --> models
    router --> acestep
    router --> art
    router -- search --> qdrant
    router --> reranker
    words -- titles --> qdrant
    bible -- search --> qdrant
    bible -- embed --> reranker
    ingest -- write --> qdrant
```

## Services

| Repo | What it does |
|---|---|
| [ai-router](https://github.com/blantz777/ai-router) | The single entry point for every AI client. Speaks the OpenAI, Anthropic, Ollama and Gemini wire formats, routes each request to the right model and node, adds RAG and web search, and serves MCP tools. Spring Boot + LangChain4j. |
| [git-agent](https://github.com/blantz777/git-agent) | An autonomous coding agent served over MCP: reviews, documents and tests code, fixes issues as pull requests, and scaffolds whole new applications through a plan → code → build → review pipeline. |
| [spock](https://github.com/blantz777/spock) | A React chat app with a small Spring Boot backend, talking to the router (or any OpenAI-compatible provider): streaming answers, file attachments and diffs, project workspaces that open pull requests through git-agent, answers read aloud, dictation, and saved conversations kept per signed-in person. Runs at the top of a site or under a path behind a reverse proxy. |
| [ingest-watcher](https://github.com/blantz777/ingest-watcher) | Watches staging folders, extracts text with Apache Tika, embeds it and stores it in Qdrant for retrieval. |
| [reranker](https://github.com/blantz777/reranker) | A Python cross-encoder reranker and embedding server on the GPU, with a TEI-compatible API. |
| [mealie-helper](https://github.com/blantz777/mealie-helper) | A phone-first page that turns a cooking video, recipe site or description into a recipe in a self-hosted [Mealie](https://mealie.io) cookbook. |
| [music-maker](https://github.com/blantz777/music-maker) | **Try it: [www.blantz.net/music](https://www.blantz.net/music/).** A one-question-per-page wizard that turns a few answers about someone (names, the occasion, a shared story, a style) into a personalized song: lyrics from a local language model, music from [ACE-Step](https://github.com/ace-step/ACE-Step-1.5), both through the router. Each song gets a painted cover embedded in its MP3, and any song, audio file or link to one can become a slideshow, from your own photos or pictures painted to fit the lyrics (Z-Image and Qwen-Image on MLX, also through the router), played with pan, zoom and crossfades or exported as an MP4 with ffmpeg. A song's lyrics can also be had as a picture to print, set inside a heart or wound like a record's groove, drawn in code so every word is the song's own. A song can be sent as a gift page and a slideshow shared by a link, and the singer can sing a name before a song is made, to check how it is pronounced. Everyone sees what was made; only its maker can rename or delete it, without accounts. |
| [poster-maker](https://github.com/blantz777/poster-maker) | **Try it: [www.blantz.net/posters](https://www.blantz.net/posters/).** A three-step wizard that turns a photo into a picture: the photo (a file or a public link) and who is in it (how many people, any dogs, cats, birds or other pets, a hat that should stay on), what to make of it, then the words. Twelve kinds: a poster in one of ten styles (action thriller, western, science fiction, magazine cover, ...), a painted portrait, a watercolour portrait (its words under it, on the paper), a mug shot, a postcard, an old photograph, the people at another age, "Through the years" (the photo beside three paintings of the same people, older each time), a photo booth strip of four frames with four faces, and black and white, a negative and an unfinished jigsaw puzzle. The painted kinds come from FLUX.2 klein on MLX, through the router, with the prompt worded as an edit of the photo so that faces stay recognisable, and the photo is used once and never kept; the strip and the sheet of ages are several paintings put together by the app; the last three are made by the app itself from the photo, at once, with phone photos turned upright first. A linked photo is fetched from public addresses only. The words are lettered by the app in Java2D, since picture models can't spell small text; only a poster needs a title. Everyone sees the pictures; only its maker can reword or delete one, without accounts, and each maker has limits on how many are kept and in line. |
| [maze-maker](https://github.com/blantz777/maze-maker) | **Try it: [www.blantz.net/mazes](https://www.blantz.net/mazes/).** Mazes to solve in the browser or print. Pick a level and drag a path along the passages, or use the arrow keys; every maze is drawn in code from a seed, so its address brings the same maze back. Each level is carved a different way: Easy depth first (long winding corridors), Medium by Wilson's algorithm, Hard by Kruskal's with extra walls taken down, so it has loops and following one wall is no sure way out. No model involved. |
| [word-search](https://github.com/blantz777/word-search) | **Try it: [www.blantz.net/wordsearch](https://www.blantz.net/wordsearch/).** Word searches to solve in the browser or print. Pick a world (Star Trek, Star Wars, Marvel, the Arrowverse) and a level; the words are the titles of that world's biggest articles in the cluster's vector store, so no model writes them, and the puzzle is drawn in code from a seed, so its address brings the same puzzle back. |
| [spot-the-difference](https://github.com/blantz777/spot-the-difference) | **Try it: [www.blantz.net/spot](https://www.blantz.net/spot/).** A spot-the-difference puzzle painted every day. The scene is painted once (Z-Image), then painted again with one thing changed at a time (FLUX.2 klein, through the router), and only the patches that really differ are pasted into a copy of the scene, so everything else is the same pixel for pixel. Tap a difference in either picture to ring it, or print the pair. |
| [mcpsample](https://github.com/blantz777/mcpsample) | A minimal reference MCP server built on the `mcpserver` library. |

## Libraries

Small, focused Java 27 libraries the services share. Each builds on its own from a lone clone.

| Repo | What it does |
|---|---|
| [mcp-api](https://github.com/blantz777/mcp-api) | The framework-free tool model shared by the MCP libraries. |
| [mcpserver](https://github.com/blantz777/mcpserver) | Turns a Spring Boot app into an MCP server (HTTP or stdio) without writing protocol code. |
| [mcpclient](https://github.com/blantz777/mcpclient) | Consumes tools from external MCP servers and re-exposes them as local tool definitions. |
| [frontend-protocols](https://github.com/blantz777/frontend-protocols) | The chat wire-format layer (Anthropic, OpenAI, Ollama, Gemini), with streaming, decoupled from any model or routing policy. |
| [cloud-chat](https://github.com/blantz777/cloud-chat) | Tiny, framework-free clients for OpenAI-compatible and Anthropic chat APIs. |
| [rag-common](https://github.com/blantz777/rag-common) | The Qdrant RAG contract shared by the writer (ingest-watcher) and the reader (ai-router). |

## Build and tooling

| Repo | What it does |
|---|---|
| [build-logic](https://github.com/blantz777/build-logic) | The Gradle convention plugin every app uses: formatting, linting, coverage, mutation and architecture gates. |
| [cluster-build](https://github.com/blantz777/cluster-build) | The umbrella build plus operations tooling: CI, releases with smoke tests and automatic rollback, nightly dependency scans, Renovate, monitoring. |

## How it's built

- **Java 27, Spring Boot 4.2, Gradle**; Python for the GPU services and operations scripts.
- **Quality gates:** the Java repos have to pass these, or the build, the push or the deploy
  stops (details below).
- **Security:** gitleaks before every push and in CI, a nightly OWASP dependency-check / npm audit /
  pip-audit scan that files and closes its own issues, and Renovate for updates.
- **Operations:** launchd services on Apple Silicon Macs, versioned releases, smoke tests with
  automatic rollback, Grafana monitoring and alerting.
- **Built with AI:** much of this code is written together with Claude Code, under the same gates
  as everything else.

## The quality gates

| Gate | What has to be true | When it runs |
|---|---|---|
| **Code coverage** | At least **95% of lines and 95% of branches** covered by tests (JaCoCo for Java; Vitest for the React frontends) | Every build (`check`) |
| **Mutation testing** | PIT changes the code (flips conditions, drops calls, alters return values) and the tests must catch it: a mutation score of at least **95%**, and **100%** for the three MCP libraries | On every push, for the classes it changed; before every deploy, for the whole repo; a full run every week |
| **Formatting** | google-java-format via Spotless; sources are reformatted on every build | Every build |
| **Static analysis** | PMD with a shared ruleset, and Error Prone (compiler-level bug patterns) with NullAway for null safety | Every build |
| **Architecture rules** | ArchUnit, in every service: no new package cycles, field injection, `java.util.logging`, Joda-Time, `System.out`, or direct environment reads | Every test run |
| **Dependency hygiene** | No unused dependencies (Dependency Analysis plugin) | Every build |
| **Secrets** | No keys, tokens or private details in any commit (gitleaks) | Before every push, and in CI |
| **Vulnerabilities** | No dependency with a known CVSS 7+ vulnerability (OWASP dependency-check, npm audit, pip-audit) | Nightly; findings become issues that close themselves when fixed |

Coverage says the tests *ran* the code; mutation testing says the tests would actually *fail* if
the code were wrong. Holding both at 95% keeps the tests honest.

## Other unrelated projects

| Repo | What it does |
|---|---|
| [homebridge-tivo-control](https://github.com/blantz777/homebridge-tivo-control) | TiVo controls for Homebridge (TypeScript). |
