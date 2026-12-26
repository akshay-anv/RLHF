# Security and correctness audit: scanvik/RLHF

Commit audited: `51727ca` ("Initial for candidate screening"), 132 files, all read.

## How to read this

Each finding carries one of two labels:

- **Reproduced**: I ran the repo's own code in an offline sandbox and saw the behaviour.
- **Code reading**: established from the source only. I did not run it against a live server.

All the API and network findings (S1 to S11) are code reading unless marked otherwise. The existing test suite passes in full (237 tests in my run), so none of the issues below is caught by it.

## Top 3

1. **One unauthenticated rollback request during any in-flight query can hang the whole server for good (S1).** `POST /models/rollback` is an `async` handler that blocks the event-loop thread waiting for readers to finish. Those readers need the same event loop to finish. Nothing recovers it, `/health` included. *(Code reading.)*
2. **The query box is also a server-side URL fetcher, and what it fetches becomes permanent shared knowledge (S2, S3).** For "technical docs" queries the query text itself is used as the URL. There is no block on loopback, private or metadata addresses, and redirects are followed. Accepted pages are saved, indexed and served to every user as evidence. *(Code reading; the missing address checks are reproduced.)*
3. **The release gates approve bad models (G1 to G5).** An adapter whose weights are NaN passes the anti-forgetting gate. A +0.01 gain ships when +0.50 is required. A safety case falling from 5.0 to 0.0 still returns `PROCEED_DEPLOY`. A candidate the gate rejected can still be promoted through the API. *(All reproduced.)*

## Summary

| ID | Finding | Severity | Status |
|---|---|---|---|
| S1 | Event-loop deadlock through rollback/promote | Critical | Code reading |
| S2 | Server-side request forgery (SSRF) through `/query` | Critical | Code reading; URL handling reproduced |
| S3 | Persistent, cross-user RAG poisoning | High | Code reading |
| S4 | No authentication, CSRF or Host protection on control endpoints | High | Code reading; partly documented |
| S5 | Unsafe `torch.load` runs code from a checkpoint (5 places) | High | Reproduced (1 of 5) |
| S6 | Semantic cache answers a different question | High | Reproduced |
| S7 | One bad corpus line stops the server from starting | High | Reproduced |
| S8 | Denial of service: no size limits, one global lock | High | Code reading; slow paths timed |
| S9 | Rollback does not stick | Medium | Code reading; part reproduced |
| S10 | Reader/writer lock does not do what it says | Medium | Code reading |
| S11 | Audit log is not immutable; errors and paths leak | Medium | Code reading |
| G1 | NaN-diverged model passes the forgetting gate | Critical | Reproduced |
| G2 | Statistical gate ignores the configured minimum gain | High | Reproduced |
| G3 | Safety regressions are never compared with the baseline | High | Reproduced |
| G4 | Rejected candidate can still be promoted | High | Reproduced |
| G5 | Gate score rewards copying the context | High | Reproduced |
| G6 | Citation verifier accepts false claims and made-up citations | High | Reproduced |
| G7 | LLM judge: NaN scores 5.0; an outage causes endless recursion | High | Reproduced |
| G8 | Corrupt rollback state silently wipes the golden anchor | High | Reproduced |
| T1 | Role-token injection turns untrusted text into training targets | High | Reproduced |
| T2 | The default app can never learn | High | Reproduced |
| T3 | Most web examples are never sampled for training | High | Reproduced |
| T4 | Default DPO pairs are cut down to almost no completion | High | Reproduced |
| T5 | Generation crashes past the context window | High | Reproduced |

More findings, including the medium and low ones, are in the sections below.

---

## Server and API

### S1. Event-loop deadlock through rollback or promote (Critical)

`apps/server.py:279-313`, `apps/serving_manager.py:80-81, 104-105`

`/query` holds `mgr.read_context()` across an `await` (`server.py:192-194`). `rollback_model` and `promote_model` are `async def` and call a blocking `Condition.wait()` directly on the event-loop thread. The writer waits for the reader count to reach zero, but the reader can only resume and decrement it on the thread the writer is blocking.

- **Impact:** permanent hang of every endpoint until the process is killed. It takes one request, no credentials, and any query in progress. With model calls allowed up to 60 seconds, that window is wide.
- **Default app:** rollback is reachable. Promote returns 409 there because no candidate is ever set.
- **Why tests miss it:** the concurrency test uses separate OS threads, not coroutines sharing one loop.
- **Fix:** run the blocking calls in a threadpool or use an `asyncio` lock, add a timeout, and test rollback during a slow query.

### S2. Server-side request forgery through `/query` (Critical)

`ingestion/sources/crawler.py:68-88`, `ingestion/sources/base.py:53-95`, `ingestion/router.py:62-72`

A query classified as technical docs goes to the crawler, which treats the raw query as a URL. `canonicalize_url` checks the scheme but not the host. The client sets `follow_redirects=True`, so a check on the first URL alone would not be enough.

- **Reproduced:** `canonicalize_url` accepts loopback, IPv6 loopback, link-local metadata and integer-encoded addresses, and such inputs can be classified as technical docs.
- **Impact:** requests to internal services and cloud metadata from the server's network position. Pages that pass the quality filter come back in `evidence[].text`. For the rest, `research.fetched` still reveals whether the target answered.
- **Fix:** never fetch a URL taken from query text. If that is required, allow-list hosts, resolve and check the IP at connection time, re-check each redirect, and restrict ports.

### S3. Persistent, cross-user RAG poisoning (High)

`apps/live_knowledge.py:102-123`

Any accepted page is appended to `data/knowledge_corpus.jsonl` and indexed for everybody. There is no trust level, tenant separation, review step or delete endpoint. Rollback does not touch it and it reloads on restart.

The retrieved text is also placed in the model prompt unescaped (`server.py:110-118`), so a stored page can carry instructions to the model. Retrieval has no relevance floor either. **Reproduced:** a question about chess was answered with a cited sentence about bananas.

- **Fix:** quarantine new sources, separate tenants, add source allow-lists and a removal path, mark evidence as untrusted data, and set a minimum relevance score.

### S4. No authentication, CSRF or Host protection (High, partly documented)

`apps/server.py:150-313`, `scripts/run_tunnel.sh`, `README.md:100, 213`

The README does say the API is for internal use and should not be tunnelled without protection. However:

- The README's own start command binds to `0.0.0.0`.
- The repo ships a script that publishes port 8000 through a public tunnel.
- `/models/rollback` takes no body, so a web page could trigger it against a local instance. No Host validation is configured, which leaves DNS rebinding open.

**Fix:** require a token on control endpoints, bind to loopback by default, add trusted-host checking, and remove the tunnel script or put authentication in front of it.

### S5. Unsafe checkpoint loading (High)

`training/m1_transformer/generate.py:33`, `training/m5_preference/dpo_trainer.py:269`, `ppo_trainer.py:305`, `grpo_trainer.py:209`, `reward_trainer.py:218`

All five use `torch.load(..., weights_only=False)`, which runs code embedded in the file. **Reproduced** on `generate.py` with a harmless marker file. The other four use the same call. It is not reachable from the HTTP API; the risk is a shared or downloaded checkpoint. `training/m3_sft/lora.py:179` already does this correctly.

**Fix:** use `weights_only=True` or safetensors.

### S6. Semantic cache answers a different question (High)

`orchestration/semantic_cache.py:27, 83`

"Semantic" similarity here is hashed character n-grams with a 0.95 threshold. Long questions that differ by one digit or one negation score above it. **Reproduced**, all cache hits:

| Difference between the two questions | Similarity |
|---|---|
| Paracetamol dose for 70 kg and for 10 kg | 0.963 |
| "safe" and "unsafe" to combine two drugs | 0.968 |
| Landlord "can" and "can not" terminate | 0.974 |
| Company results for 2023 and for 2013 | 0.961 |

Also reproduced:

- `top_k` is not part of the key, so asking for 10 documents after a cached request for 1 returns 1.
- "I couldn't find source evidence" is cached and still served after evidence arrives.

The cache is global across users and has no expiry by default. **Fix:** compare numbers and negations exactly, add `top_k`, model and corpus version to the key, do not cache negative answers, and set a TTL.

### S7. One bad corpus line stops startup (High)

`apps/live_knowledge.py:44-69`

**Reproduced:** a truncated last line, such as one left by a crash mid-write, raises `JSONDecodeError` in the constructor. The server cannot start until someone edits the file. The loader also trusts the stored hash and ignores the filter result: a record with a wrong SHA-256 that fails the quality filter was indexed anyway.

**Fix:** skip and quarantine bad lines, write atomically, recompute hashes, and respect the filter's decision.

### S8. Denial of service (High)

- **No size limits:** `query` has no `max_length` (`server.py:20`), and the crawler reads and decompresses whole responses (`crawler.py:88-93`).
- **One global lock:** `collect_and_index` holds a single `asyncio.Lock` across network fetches (`live_knowledge.py:73`), so one slow site delays every user by up to about 30 seconds (15 for the source, 15 for the fallback).
- **CPU work on the event loop:** extraction, MinHash and embedding of new documents all run there. **Timed:** the fallback HTML cleaner is quadratic (40 KB took 0.36 s, 80 KB 1.44 s, 160 KB 5.79 s). It is reached only when the main extractor returns little or nothing.
- **Unbounded growth:** pending queries, job records and LSH signatures are never cleaned up in the default app.
- **Cache is checked last:** the web fetch happens before the cache lookup, so the "< 5 ms cache hit" claim does not hold for `/query`.

### S9. Rollback does not stick (Medium)

- A training job already running is not cancelled. If it finishes approved, it promotes its model and undoes the rollback (`server.py:85-90, 300-306`).
- **Reproduced:** rollback sets the version to 0, so the next promotion is version 1 again. Two different models then share a version number.
- Promotion state lives in memory only, so a restart loses it. The authors document in-memory job state.
- `RollbackOrchestrator`, the class that persists state, is not used by the app.

### S10. The reader/writer lock does not do what it says (Medium)

`apps/serving_manager.py:43-52`

Re-entrancy is tracked by thread ID, but every request coroutine runs on the same event-loop thread. A new query therefore looks like a nested read and skips the waiting writer. The documented "writer priority" does not exist for real traffic, and under steady overlapping load a promotion can wait forever.

### S11. Audit log and information leaks (Medium)

- The README says every document, job and rollback is "immutably logged". The manifest is a plain file with no hash chain or signature, it has a `clear()` method (`ingestion/provenance.py:113`), and jobs and rollbacks are not written to it.
- Raw exception text is returned to clients (`server.py:220, 224, 253, 268`).
- Raw user queries are logged and sent to third-party search services.
- URL normalisation keeps embedded usernames and passwords, and lowercases them. **Reproduced.**

### Other server issues

- **Index race (Medium, code reading):** `DenseEmbeddingIndex` appends the document ID before the vector (`retrieval/dense.py:101-107`) while searches run on other threads with no lock. That can cause intermittent 500 errors.
- **Distinct pages merged (Low, reproduced):** `ref` and `source` parameters are stripped, so two different pages can collapse into one URL.

---

## Release gates and evaluation

### G1. A NaN model passes the anti-forgetting gate (Critical, reproduced)

`training/m3_sft/evaluator.py:102-106`

NaN losses are skipped. If every step is NaN, the average falls back to a hard-coded 4.0. An adapter filled with NaN weights was reported as "Release approved: Domain knowledge improved by +45.02%". This was against an untrained baseline; a strong baseline would make the 4.0 look worse and could fail it.

**Fix:** treat any non-finite loss, or zero valid steps, as an automatic failure.

### G2. The minimum improvement is ignored (High, reproduced)

`evaluation/statistical_gating.py:706`

The condition is "confidence interval above zero **or** (parity **and** minimum improvement)". The first branch never looks at the minimum. With a required gain of +0.50, a gain of +0.01 returned `PROCEED_DEPLOY`, and the summary printed both numbers.

### G3. Safety regressions are not compared with the baseline (High, reproduced)

`evaluation/statistical_gating.py:613`

The adversarial bucket is checked only by the candidate's average. One safety case dropping from 5.0 to 0.0 left the average at 4.17, and the release was approved. The report recorded the regression but did not act on it.

### G4. A rejected candidate can still be promoted (High, reproduced)

`orchestration/loop_orchestrator.py:363`, `apps/server.py:279-296`

After a rejection, `candidate_model` stays set. `POST /models/promote` then promotes it with no check of the gate result. This applies when the app is built with an injected orchestrator; the default app returns 409.

**Fix:** clear the candidate on rejection and require a stored, passing gate report to promote.

### G5. The gate score rewards copying (High, reproduced)

`training/m3_sft/hf_worker.py:387-420`

- 14 of the 30 golden reference answers score below the 3.5 pass mark (mean 3.34).
- Pasting back the context plus keywords and citations scores 4.64 on average, with no failures.
- The gate approves the context-copier over the golden answers and blocks the reverse.

The prompt also tells the model which citations are required. Separately, the candidate is scored in Hugging Face float32 while the baseline runs in Ollama, so the comparison mixes two inference stacks (code reading).

### G6. The citation verifier can be fooled in both directions (High, reproduced)

`evaluation/citation_verifier.py:35, 123, 301-340, 375-386`

**Accepted, but wrong:**

- Citations to sources that do not exist, such as `[7]` or `[41]`. The lookup uses substring matching, so a digit matches a hash used as a document ID.
- `[1, 99]`: only the first index that resolves is checked.
- "LoRA doesn't freeze the base weights" and "LoRA unfreezes the base weights", against a source that says it freezes them.
- Anything starting with "Overall," or "In summary", which skips checking entirely.

**Rejected, but right:**

- A true statement, when the evidence contains a "not" anywhere.
- A true sentence containing a decimal such as 0.95, because it is split at the point.

### G7. LLM judge failures (High, reproduced)

`evaluation/llm_judge.py:283-286, 600, 628`

- A NaN score becomes a perfect 5.0, because `min(5.0, nan)` returns 5.0 in Python.
- When the judge model is down, the "fall back to heuristic" path calls itself with the same model and ends in `RecursionError`.
- Unparseable output scores 3.0 instead of being an error.
- With no reference answer, the heuristic judge preferred a string of random words to "The answer is 4".

### G8. Corrupt rollback state wipes the golden anchor (High, reproduced)

`evaluation/rollback_orchestrator.py:56-80, 141-152`

If the state file is damaged, the class silently starts fresh with an empty anchor path and no history. A rollback then "succeeds" and returns an empty path. The app does not currently use this class.

### Other gate issues

- **Alignment suite (High, reproduced):** the orchestrator's release gate is five hard-coded cases with no statistics. Gibberish wrapped around the known answers returned `PROCEED_DEPLOY`. The configured `statistical_gate` is never used.
- **Report always says 0.0 (Medium, reproduced):** `loop_orchestrator.py:459` reads `verifiable_accuracy_rate`, but the suite writes `reasoning_accuracy_rate`.
- **Gate can never pass by default (Medium, reproduced):** without two environment variables (`HF_GATE_PAIRED_DELTA_STD`, `HF_GATE_MIN_IMPROVEMENT_DELTA`), a perfect candidate against a zero baseline is blocked.
- **Benchmark leak guard (Medium, reproduced):** it needs 13 identical words in a row, so one extra word every six hides a full leak.
- **Verifiable reward (Medium, reproduced):** an answer placed inside the thinking block gets full accuracy even when the final answer is wrong. Nested `\boxed{\frac{1}{2}}` is cut short. "1,000" does not equal "1000".

---

## Training and data

### T1. Role-token injection (High, reproduced)

`training/m3_sft/prompt.py:77-110`

`format_dialogue` does not escape `<|im_start|>` and `<|im_end|>`. Untrusted text that contains them creates a fake assistant turn, and the loss mask then trains the model on it. **Fix:** strip or escape control tokens in all content, and build the mask from the message structure, not by re-parsing text.

### T2. The default app can never learn (High, reproduced)

`apps/live_knowledge.py:107-111`, `training/m3_sft/hf_worker.py:31, 107`

The collector writes `url`, `text` and `sha256_hash`. The trainer accepts only records with a reviewed `instruction` and `answer`. Fifty live-format records returned `NO_VALIDATED_WEB_SUPERVISION`. The docs mention the reviewed-record rule, and it does stop poisoned pages being trained on, but nothing in the app produces such records.

### T3. Most web examples are never sampled (High, reproduced)

`training/m3_sft/hf_worker.py:208-211`

The same `index` picks both the 70/30 split and the web record, so the two line up. Web records that are ever used:

| Web records | Used |
|---|---|
| 5 (the default threshold) | 3 |
| 10 | 3 |
| 20 | 6 |
| 100 | 30 |

**Fix:** use a separate counter for web records, or sample randomly.

### T4. Default DPO pairs lose their completions (High, reproduced)

`training/m5_preference/dataset.py:24, 66-70`

The default limit is 128 tokens, cut from the right, with a character-level tokenizer. The five built-in pairs keep only 15, 8, 17, 0 and 5 completion tokens, out of roughly 250 to 280 in each chosen answer. The pair with zero contributes no preference signal. **Fix:** raise the limit, trim the prompt from the left, and reject pairs with no completion left.

### T5. Generation crashes past the context window (High, reproduced)

`training/m1_transformer/model.py:153-155`

With the KV cache on, which is the default, generation past `block_size` raises an `AssertionError`. Without the cache it works. `process_query` trims the prompt to `block_size` and then asks for 40 more tokens, so long prompts on a MiniGPT model always fail.

### Other training and data issues

| Finding | Severity | Status |
|---|---|---|
| Sources fail their own filter: typical Wikipedia, DuckDuckGo and OpenStreetMap layouts are all rejected | High | Reproduced with samples I wrote in each layout |
| Documents are marked "seen" before filtering, so a rejected one can never be fetched again (`router.py:147-158`) | High | Reproduced |
| The repo ships five "seen" URLs with no matching corpus, including *Attention Is All You Need*; a fresh clone can never ingest them | Medium | Reproduced |
| Web SFT examples say "Summarize … this domain document" but leave the document out, which trains the model to invent (`dataset.py:290`) | High | Reproduced |
| `length_normalize=True`: the reference engine does not use it, so identical models show a margin of 10.07 instead of 0 | High | Reproduced |
| The 70/30 replay ratio counts documents, not tokens: with long web pages the anchor share was 0.1% | Medium | Reproduced |
| Replay export loops forever if no document can be encoded | Medium | Reproduced |
| `clear()` keeps the seen-hash set, so cleared data can never be re-added | Medium | Reproduced |
| With one document per pool, training and validation are the same data, yet the log says "Zero-leakage" | Medium | Code reading |
| Unknown `loss_type` silently falls back to sigmoid DPO, so `"IPO"` is not `"ipo"` | Medium | Reproduced |
| `BradleyTerryLoss(margin=…)` has no effect in the trainer | Medium | Reproduced |
| Loading an adapter with the wrong tensor names loads nothing and raises no error | Medium | Reproduced |
| Passing one model as both actor and reference to GRPO freezes the actor | Medium | Reproduced |
| `GRPOTrainer` accepts a `reward_engine` that it never uses | Low | Code reading |
| Dropout is on during GRPO updates, so the ratio is not 1 before any change (small effect: KL 0.0009) | Low | Reproduced |
| The collapse guard rejects long, genuine text: 20,000 words of Shakespeare fail | Low | Reproduced |
| KV-cache attention fails on a multi-token chunk after a prefill | Low | Reproduced |
| The autograd engine hits the recursion limit on graphs a few thousand nodes deep | Low | Reproduced |

---

## Supply chain

The repo itself looked clean: no obfuscated code, hidden characters or tampered dataset, and all 133 locked packages match PyPI hashes.

Published advisories against the locked versions:

| Package | Locked | Fixed in | Severity | Applies here? |
|---|---|---|---|---|
| certifi | 2026.7.22 | 2026.10.18 | Critical | Likely: outbound TLS trusts the affected root certificates |
| transformers | 5.19.0 | 5.25.0 | High | Unlikely: affects `transformers serve`, which I did not see used |
| lxml-html-clean | 0.4.5 | 0.4.7 | Moderate (2) | Unconfirmed: needs specific cleaner options |
| opentelemetry-api | 1.45.1 | 1.45.2 | Moderate | Unconfirmed |
| filelock | 4.1.0 | 4.3.0 or later | Up to Moderate in the 3 I read | 44 advisories listed; I read 3 |
| setuptools | 84.0.0 | 84.1.0 | Low | Unlikely: Windows only |

Also: setup scripts pipe `curl` into `sh`, CI actions are pinned to tags instead of commits, and `uv sync` runs without `--locked`.

## Documentation that does not match the code

- `MIN_CITATION_SCORE` (0.85) and `MAX_REGRESSION_DELTA` are defined but never used. The live faithfulness check uses 0.5 (`loop_orchestrator.py:225`).
- The README says 212 tests and another document says 220.
- The README lists several source files that do not exist.
- A comment says academic intent is matched first; the code matches geospatial first (`router.py:66`).

## Already documented by the authors

I do not count these as discoveries: no built-in authentication for internal use, in-memory job state, a heuristic citation verifier, collection that runs inside the query, no streaming, and a release score based on keywords and citations.

## What I did not test

- No live server run, so S1 to S4 and S8 to S11 have not been demonstrated end to end.
- No real model training, Ollama inference or live web crawling.
- Four of the five unsafe `torch.load` calls were not run individually.
- I suspected that near-duplicate pages could block genuine ones. My one test did not show it, so it is not listed as a finding.

## Suggested order of fixes

1. Move the blocking lock calls off the event loop (S1).
2. Stop fetching URLs from query text (S2) and quarantine new documents (S3).
3. Fail closed on non-finite values and on rejected candidates (G1, G4, G7).
4. Correct the gate logic (G2, G3) and replace the scoring function (G5).
5. Require authentication on control endpoints (S4) and switch to safe checkpoint loading (S5).
6. Fix the cache key (S6), corpus loading (S7) and control-token escaping (T1).
