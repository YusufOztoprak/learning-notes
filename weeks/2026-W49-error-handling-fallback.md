---
week: 2026-W49
dates: 30 Nov – 6 Dec 2026
block: AI Backend — Error handling & fallback path
topic: Timeouts, transient vs. permanent errors, keyword fallback, 503
sources:
  - "No external reading — learned by breaking evorag on purpose and measuring"
  - "evorag commits 7c6db6e, 760060d, 446836b"
project: https://github.com/YusufOztoprak/evorag
tags: [error-handling, fallback, timeouts, openai, postgres, full-text-search, evorag]
---

# Week 10 — Error handling & fallback path

## Key concepts

### 1. Defaults are a decision someone else made for you
The OpenAI SDK's defaults: 5 s connect timeout, **600 s read timeout**, **2 retries**. If OpenAI accepts the connection but never answers, one request can wait `3 × 600 s` ≈ half an hour. I measured the other case by pointing the SDK at an address that never answers (`OPENAI_BASE_URL=http://10.255.255.1`):

```
3 attempts × 5 s connect timeout + backoff ≈ 16.35 s  →  plain-text 500, no request ID
```

### 2. Choosing a timeout from data, not from a guess
Worst-case wait = `(max_retries + 1) × timeout`. My measured embedding latencies: usually 0.2–0.4 s, slowest normal call 3.4 s. → `timeout = 10 s`, `max_retries = 1`, worst case ≈ 20 s.
- Too short → giving up on calls that would have succeeded.
- Too long → the user waits for nothing.
- My first idea was 240 s × 3 retries "in case it becomes a queue system". That would be 16 minutes for an interactive API. Patience belongs in the queue (retry the job later), not in one blocking call. And the values are config, so a future worker can set its own.

Note: `timeout=10.0` as a single number applies to every phase, so the **connect** limit also went from 5 s to 10 s. That is why the "unreachable" case got slightly longer (16 s → 20.5 s), while the "hangs after connecting" case dropped from ~30 min to 20 s.

### 3. Transient vs. permanent errors
Test: *would the same request succeed later without any change on our side?*

| Error | Type | Why |
|---|---|---|
| `APITimeoutError`, `APIConnectionError` | transient | network / OpenAI unreachable |
| `RateLimitError` (429) | transient | slow down and it passes |
| `InternalServerError` (5xx) | transient | OpenAI's own problem |
| `AuthenticationError` (401) | **permanent** | wrong key — our configuration |
| `BadRequestError` (400) | **permanent** | the request itself is wrong |

Permanent errors get **no fallback**: a fallback would hide a bug or misconfiguration. With a wrong API key, evorag would silently serve keyword results forever. Permanent errors must stay loud (500 + logs).

(`APITimeoutError` is a subclass of `APIConnectionError`, so catching the parent covers both.)

### 4. A domain error owned by the port
The use case decides on the fallback, so it must catch the error. But importing `openai` in the use case would break the dependency rule. So:

```
shared/ports.py                EmbeddingProvider + EmbeddingUnavailableError   (inner)
        ▲ implements / raises
adapters/openai_embeddings.py  catches openai errors → raises EmbeddingUnavailableError (outer)
```

Same idea as "the caller owns the interface" (W40), applied to errors. Switching providers would not touch the use case. `raise ... from exc` keeps the original error in the traceback.

### 5. Degrade vs. refuse
Both endpoints hit the *same* transient error. The difference is whether an alternative path exists:
- **Search** can still produce a useful answer without an embedding — the chunk text is in the database → fall back to full-text search, return `200` with `"mode": "keyword"`.
- **Ingestion** cannot: a chunk can't be stored without its vector → `503 Service Unavailable` + `Retry-After: 30`, nothing saved (chunks are embedded *before* they are written).
- `500` = "I have a bug, retrying won't help". `503` = "temporarily unavailable, retry later". The client can act on the difference.
- The real ingestion fallback ("accept now, embed later") needs a queue → RabbitMQ block.

### 6. Postgres full-text search
- `to_tsvector('english', text)` → stems + positions, stopwords removed: `'act':3 'herit':5 'natur':1 'select':2 'variat':6` (`on` dropped, position 4 kept empty).
- `websearch_to_tsquery` joins words with **AND**: `'natur' & 'select' & 'work'` → **0 rows**, because no chunk contains "work". User questions ("How does X work?") almost always contain words the answer doesn't.
- Fix: join with **OR** (`natur | select | work`) and rank with `ts_rank(..., 1)` (normalized by document length).
- Keyword search is fast (~90 ms here) but has no idea of meaning: stemming matched "second **nature** … **select** for large brains" to "**natural selection**". Length normalization pushed that chunk down (0.0405 → 0.0059 vs 0.0106) but could not remove it. → Keyword results are labelled, never presented as equal to semantic ones.
- `to_tsquery` treats `& | ! ( )` as operators, so user input is reduced to words (`\w+`) first — otherwise "C++ & (Rust)!" would be a syntax error exactly when the fallback is needed.
- The query's expression must match the GIN index expression (`to_tsvector('english', content)`), so `'english'` is passed as a SQL literal, not a bound parameter.

## How I applied it in my project

| | Before | After |
|---|---|---|
| Search, OpenAI unreachable | 16.35 s → `500`, plain text | 20.5 s → `200`, `"mode": "keyword"`, same ranking as in psql |
| Ingest, OpenAI unreachable | `500` | 20.5 s → `503` + `Retry-After: 30`, nothing saved |
| Logs | one long traceback | `embedding.failed` → `search.fallback` → `request.completed` (same `request_id`) |
| `x-request-id` on errors | missing (exception escaped the middleware) | present (`HTTPException` is turned into a response inside it) |

- `config.py`: `openai_timeout_seconds`, `openai_max_retries`
- Adapter translates transient errors; new `embedding.failed` WARNING log
- `SearchChunks` returns `SearchResult(hits, mode)`; new `KeywordSearcher` port
- `PgVectorChunkStore.find_by_keywords` + GIN index migration
- 34 tests, including the first route test (`app.dependency_overrides` to swap in fakes, `try/finally` to clean up)

**Mistakes I made (and what caught them):**
- `find_by_keywords` was indented one level too deep → it lived *inside* `find_similar`, after its `return`. All tests passed (they use the in-memory fake); the live fallback returned 500. Caught by the logs: `search.fallback` appeared, then a 500 ~3 ms later. Now covered by a test.
- `literal_column("english")` without inner quotes → SQL `to_tsvector(english, …)` = a column name.
- Typo `find_by_keywwords` in the fake → Python's "Did you mean…?" pointed at it.
- A test named `…reports_semantic_mode` that asserted the *score* → it would pass even if the mode were wrong. Test what the name says.
- Expected `ValueError` where `EmbeddingUnavailableError` was raised → a red test can mean the *expectation* is wrong, not the code.

**Reading pytest errors:** `NameError` = missing import · `AttributeError` = wrong name or wrong place · `AssertionError` = code ran, result differs.

## Still unclear

- Should the connect timeout be shorter than the read timeout (e.g. `httpx.Timeout(10, connect=3)`)?
- Large documents embed many chunks in one call — does 10 s cut legitimate ingestion? Needs measuring.
- If OpenAI is down for minutes, every search still waits ~20 s before falling back. A circuit breaker would skip straight to keyword search after repeated failures.
- Duplicate documents (same text uploaded 3×) show up as 3 identical hits.

## Blog potential

- **"My fallback search found nothing — because Postgres used AND"** — the 0-row result, AND vs OR, and "second nature" matching "natural selection".
- Transient vs permanent errors: why a fallback for a wrong API key is a bug.
