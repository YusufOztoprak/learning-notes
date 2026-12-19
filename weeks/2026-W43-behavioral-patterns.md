---
week: 2026-W43
dates: 19–25 Oct 2026 (done 2–19 Dec)
block: Backend Core — Design Patterns: Behavioral
topic: Strategy, Observer, Command + interview review of all 9 patterns
sources:
  - https://refactoring.guru/design-patterns/behavioral-patterns
project: https://github.com/YusufOztoprak/rag-service
tags: [design-patterns, behavioral, strategy, observer, command, nestjs, typescript, rag, interview]
---

# Week 4 — Behavioral Patterns: Strategy, Observer, Command

## Overview

| Pattern | Problem it solves | One-line solution | My example (rag-service) |
|---|---|---|---|
| **Strategy** | Several ways to do the same job live in one class as `if/else`; every new variant means editing it | Each algorithm in its own class behind a shared interface; the context only knows the interface | `ChunkingStrategy` with `FixedSizeChunker` and `SentenceChunker`, picked from config |
| **Observer** | The class doing the work has to call every interested component itself | The publisher emits an event without knowing who listens; subscribers react on their own | `DocumentService` emits `document.ingested`, `IngestionStatsListener` counts it, `GET /stats` |
| **Command** | A request can't be delayed, queued, retried or logged; long work blocks the HTTP request | Turn the request into an object with everything needed to run it and a single `execute()` | `IngestPubMedCommand` run by a `JobQueue`; `POST` returns `202` + job id, `GET /jobs/:id` |

Strategy is about **how** (different ways of doing one thing). Command is about **what** (an operation as an object). Observer is about **who else** reacts.

---

## Key concepts

### Strategy

**Problem:** Multiple algorithms for the same task end up as conditionals inside one class. Adding one means changing that class; testing them separately is hard.

**Solution:** Extract each algorithm into its own class implementing a common interface. The context holds a reference typed as the interface and delegates to it. The client (or a factory) chooses which strategy to plug in.

**Structure:** Context · Strategy interface · Concrete Strategies · Client

**Key points:**
- The context doesn't know which concrete strategy it has.
- Strategies can be swapped at runtime (config, user choice).
- Often combined with a Factory that picks the strategy.

**Pros:** swap algorithms at runtime, isolate algorithm code, Open/Closed
**Cons:** more classes; the client must know the strategies to choose one; overkill for one algorithm that rarely changes

### Observer (a.k.a. Event-Subscriber, Listener)

**Problem:** When something happens, several other parts of the system need to react. If the publisher calls them directly, it depends on all of them and changes every time a new one is added.

**Solution:** The publisher keeps a list of subscribers (or an event bus does) and notifies them through a common interface. Subscribers register for the events they care about.

**Structure:** Publisher · Subscriber interface · Concrete Subscribers · Client (wires them together)

**Key points:**
- The publisher doesn't know its subscribers.
- Events are named in the **past tense** (`DocumentIngested`): something already happened.
- Pass the data subscribers need in the event object, not the publisher's internals.

**Pros:** Open/Closed (new subscribers without touching the publisher), relations set up at runtime
**Cons:** the flow is harder to follow (reactions live in other files); subscriber order usually isn't guaranteed

### Command (a.k.a. Action, Transaction)

**Problem:** The same operation is triggered from many places, or it needs to be delayed, queued, logged, retried or undone.

**Solution:** Turn the request into an object holding everything needed to perform it, with a single parameterless `execute()`. Senders trigger commands instead of calling business logic directly.

**Structure:** Command interface · Concrete Command (parameters as immutable fields, delegates to the receiver) · Receiver (real business logic) · Invoker/Sender (triggers or queues commands) · Client (creates commands)

**Key points:**
- Parameters live in the command, set in the constructor; `execute()` takes nothing.
- Creating a command does nothing; work starts only when someone calls `execute()`.
- A command can be serialized → a message-queue message is a serialized command.
- Undo: history stack + state backup (Memento) or an inverse operation.
- Commands are named in the **imperative** (`IngestPubMed`) and have one handler; events are past tense and can have many.

**Pros:** SRP (invoking vs performing), deferred execution, undo/redo, compose commands
**Con:** an extra layer between senders and receivers

### How they differ

| | Question it answers | Naming | Handlers |
|---|---|---|---|
| Strategy | *How* do I do this job? | noun (`SentenceChunker`) | the one plugged in |
| Observer | *Who else* reacts when this happens? | past tense (`DocumentIngested`) | 0..n |
| Command | *What* should be done, possibly later? | imperative (`IngestPubMed`) | exactly 1 |

---

## How I applied it in my project

**Strategy — [`src/documents/chunking-strategy.ts`](https://github.com/YusufOztoprak/rag-service/blob/main/src/documents/chunking-strategy.ts)**
- `ChunkingStrategy { name; chunk(text): string[] }`, injected into `DocumentService` with a `CHUNKING_STRATEGY` token.
- `FixedSizeChunker` wraps the old `chunkText` (1000 chars, 200 overlap); behaviour unchanged, proved by a spec comparing both.
- `SentenceChunker` splits on `. ! ?` followed by a capital letter, or blank lines; packs sentences up to 1000 chars with a one-sentence overlap. The capital-letter rule avoids splitting "vs." or "e.g.".
- A factory in `document.module.ts` reads `CHUNKING_STRATEGY` from config and logs `Chunking strategy: sentence` at startup. Strategy + Factory working together.
- `DocumentService` didn't change except for using `this.chunker.chunk(text)`.

**Observer — [`src/documents/document-ingested.event.ts`](https://github.com/YusufOztoprak/rag-service/blob/main/src/documents/document-ingested.event.ts), [`src/stats/`](https://github.com/YusufOztoprak/rag-service/tree/main/src/stats)**
- `@nestjs/event-emitter`: `EventEmitterModule.forRoot()` in `AppModule`.
- `DocumentService` emits `document.ingested` with `documentId, filename, chunkCount, chunker, embeddingModel`.
- `IngestionStatsListener` uses `@OnEvent` to count documents, chunks and documents per chunker; `GET /stats` returns the snapshot.
- `DocumentService` doesn't import the listener. A Slack notification would be a new listener, no change to the publisher.

**Command — [`src/ingestion/ingest-pubmed.command.ts`](https://github.com/YusufOztoprak/rag-service/blob/main/src/ingestion/ingest-pubmed.command.ts), [`src/jobs/job-queue.ts`](https://github.com/YusufOztoprak/rag-service/blob/main/src/jobs/job-queue.ts)**
- `Command<T> { name; execute(): Promise<T> }`; `IngestPubMedCommand` holds `query`, `limit` and the receiver (`IngestionService`).
- `JobQueue` (invoker) gives each command a UUID, runs commands one at a time, and tracks `queued → running → done | failed` with `result`, `error`, `createdAt`, `finishedAt`. A failing job doesn't stop the queue.
- `POST /ingestion/pubmed` now returns `202 Accepted` with the job; `GET /jobs/:id` returns its status, 404 for unknown ids. The queue is generic, so the status endpoint isn't under `/ingestion`.
- Tests: creating a command doesn't call the receiver; the queue marks results, keeps going after a failure, and runs commands sequentially.

**End to end (one real request):**
```
POST /ingestion/pubmed?q=aspirin inflammation&limit=3   → 202 { status: "queued" }
  JobQueue → IngestPubMedCommand.execute() (Command)
    → IngestionService (Facade) → PubMedAdapter (Adapter)
    → DocumentService → SentenceChunker (Strategy) → CachingEmbeddingProvider (Decorator)
    → emit document.ingested (Observer) → IngestionStatsListener
GET /jobs/:id → done { articles: 3, ingested: 3, chunks: 10 }   (~7 s of work)
GET /stats    → { documents: 3, chunks: 10, byChunker: { sentence: 3 } }
```

## What I learned by running the code

- **Jest doesn't type-check, `npm run build` does.** Tests passed while the build was broken several times. A compile error also meant an old instance kept serving requests, so the new strategy looked inactive.
- **The build doesn't check module wiring.** Forgetting to import `JobsModule` compiled fine and crashed at startup: `Nest can't resolve dependencies of the IngestionController (IngestionService, ?)`. Read the `?` and the index.
- **One provider, one module.** Listing `JobQueue` in two modules' `providers` would create two queues: POST writes to one, GET reads the other. Provide once, export, import elsewhere.
- **A value nobody assigns is lost.** `await execute()` without `job.result = ...`, or `'failed' + err.message;` on its own line, changes nothing.
- **`catch (err)` gives `unknown`.** Use `err instanceof Error ? err.message : String(err)`.
- **Don't hardcode test values.** Writing `'PubMed down'` in the code to pass a test breaks every real error.
- **Class vs instance.** Passing `IngestionService` (the class) instead of `this.ingestionService` (the injected object).
- **A computed but unused variable is a hint**: `limit` was passed instead of `max`.
- **`return` outside the `if`**, and **`try/catch` inside the loop**, not around it, so one failure doesn't stop the queue.
- **Check auto-imports.** WebStorm imported `Logger` from `nestjs-pino` and `queue` from `rxjs`.
- **A sentence-chunked search looks cleaner**, but a small distance change (0.553 → 0.541) proves nothing without an evaluation set.

## Interview prep: all 9 patterns

Answer template (~60 s): **problem → solution → my example → cost.**

| Pattern | Trigger in a question | My example | Often confused with |
|---|---|---|---|
| Factory Method | "pick an implementation by config/type" | `useFactory` for `EMBEDDING_PROVIDER` and `CHUNKING_STRATEGY` | Builder (*which* object vs *how* to assemble one) |
| Singleton | "one shared pool / queue" | Nest providers (`PG_POOL`, `JobQueue`) | global variable; DI-managed singletons stay testable |
| Builder | "many optional parts, long constructor" | `PromptBuilder` | Factory |
| Adapter | "wrap a 3rd-party API/SDK" | `PubMedAdapter` → `LiteratureSource` | Facade (*converts* one vs *simplifies* many) |
| Decorator | "add caching/logging without changing the class" | `CachingEmbeddingProvider` | Proxy (adds behaviour vs controls access) |
| Facade | "clients call several services in order" | `IngestionService` | Adapter |
| Strategy | "different ways to do X, chosen at runtime" | `ChunkingStrategy` | Command |
| Observer | "when X happens, also do Y, Z" | `document.ingested` → stats | Command |
| Command | "queue / delay / retry / undo a request" | `IngestPubMedCommand` + `JobQueue` | Strategy, Observer |

**Practice answers I built:**
- *Strategy:* Without it, several ways of doing the same job become an `if/else` in one class, and every new variant means editing it. Each algorithm goes into its own class behind a shared interface, and the context only knows the interface. In rag-service, `ChunkingStrategy` has a fixed-size and a sentence implementation, a factory picks one from config, and `DocumentService` didn't change. The cost is more classes, and it's overkill for a single algorithm that rarely changes.
- *Observer:* Without it, the working service calls every interested component itself, depends on all of them and changes for each new one. The publisher emits an event without knowing who listens; subscribers react on their own. `DocumentService` emits `document.ingested`, and `IngestionStatsListener` counts documents and chunks, exposed at `/stats`. The cost: the flow is harder to follow, and subscriber order isn't guaranteed.
- *Adapter:* Without it, PubMed's XML and request details would leak everywhere. `PubMedAdapter` implements `LiteratureSource.search(query, limit)`, calls PubMed, parses the XML and returns `Article` objects. The cost: an extra layer, and the interface only exposes what all sources share.
- *Decorator:* `CachingEmbeddingProvider` implements `EmbeddingProvider`, returns cached vectors for texts it has seen and only calls OpenAI on a miss. The cost: more small classes, and deep stacks are hard to debug.
- *Command:* Before, the request blocked until every article was embedded. Now it's wrapped in a command, queued, and `202` + job id comes back immediately. The work takes the same time; the client polls instead of waiting.

**Quiz:** 7/10 on scenario questions.

## Still unclear

- **I can't yet explain the patterns from a blank page.** With guiding questions I found every part; without them I got stuck on Observer and Adapter. Plan: one pattern a day, four sentences, written without looking.
- **Everything is in memory.** Jobs, the queue, the stats counters and the embedding cache are lost on restart or every Render deploy. Next step would be a persistent queue (BullMQ + Redis or RabbitMQ) and storing stats in Postgres.
- **Listener errors and async:** what happens to the request if a listener throws, and should listeners be async?
- **Ingestion isn't idempotent.** Re-ingesting the same PubMed query creates duplicate documents and chunks; needs a unique key on `filename` or an upsert.
- **Job retries and limits:** no retry, no timeout, no cap on queued jobs; an unbounded `Map` grows forever.
- **Sentence chunker:** blank-line section breaks are lost when sentences are joined with a space, and the last chunk can be very short.
- **Evaluation set:** I need a small set of questions with expected documents to compare chunkers with numbers, not by eye.
- Production still runs the fixed-size chunker (`CHUNKING_STRATEGY` isn't set on Render).

## Blog potential

- "One request, five patterns": following a single PubMed ingestion through Command, Facade, Adapter, Strategy, Decorator and Observer.
- "My tests were green and my build was broken": Jest vs `tsc`, and a stale server that made a new strategy look like it didn't work.
- "Returning 202 instead of waiting": turning a slow endpoint into a queued command, and what an in-memory queue still can't do.
