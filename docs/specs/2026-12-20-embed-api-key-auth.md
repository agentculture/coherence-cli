# embed-api-key-auth

> coherence can authenticate to an OpenAI-compatible embeddings endpoint — set `COHERENCE_EMBED_API_KEY` and meaning/investiture send it as a Bearer token
> instruction: Add `_embed_api_key`() resolver in coherence/meaning/embed.py; in `embed_texts` add 'Authorization: Bearer <key>' header only when set; extend tests/`test_meaning_embed.py` (header present/absent); document in README.md, coherence/explain/catalog.py, CHANGELOG.md; run full pytest suite

## Audience

- operators of coherence embedding verbs (meaning/score,compare,trend, investiture/score,compare, assess) who point `COHERENCE_EMBED_URL` at an authenticated OpenAI-compatible endpoint — the mesh gateway and Google's OpenAI-compat /v1/embeddings — and need the CLI to authenticate
  - instruction: live check: POST <http://localhost:8001/v1/embeddings> with the gateway key as Bearer -> 200; without -> 401 (already verified 2026-12)

## Before → After

- Before: `embed_texts` POSTs {model,input} with no Authorization header, so any request to an authenticated /v1/embeddings endpoint returns 401; there is no supported way to supply a secret from the environment
  - instruction: verify against coherence/meaning/embed.py as it stands on main: httpx.Client.post with json={model,input} and no headers
- After: setting `COHERENCE_EMBED_API_KEY` makes `embed_texts` send 'Authorization: Bearer <key>' and authenticated embedding calls succeed; leaving it unset leaves requests byte-identical to today (no header), so existing unauthenticated embedders are unaffected
  - instruction: diff request headers before/after: unset env -> no Authorization header; set -> 'Authorization: Bearer <key>'

## Requirements

- `embed_texts` in coherence/meaning/embed.py is the only place that POSTs to the embeddings endpoint and sends no auth header; a `COHERENCE_EMBED_API_KEY` resolver sending 'Authorization: Bearer' when set (unset = no header) auths every embedding verb, since meaning/score, compare, trend, investiture/score, compare and assess all call `embed_texts`
  - instruction: add `_embed_api_key`() reading `COHERENCE_EMBED_API_KEY` at call time; in `embed_texts` set headers\['Authorization'\] = f'Bearer {key}' only when non-empty
  - honesty: with `COHERENCE_EMBED_API_KEY` unset, `embed_texts` sends no Authorization header and requests are byte-identical to today; all existing tests pass unchanged
- tests/`test_meaning_embed.py` (offline MockTransport) gains cases: Bearer header present when `COHERENCE_EMBED_API_KEY` is set, absent when unset; the existing 401 test becomes a success with a key
  - instruction: extend `_clear_env` in tests/`test_meaning_embed.py` to clear `COHERENCE_EMBED_API_KEY`; add `test_header_sent_when_key_set` / `test_no_header_when_unset`; rerun the 401 test with a key
  - honesty: new tests run offline via httpx.MockTransport with no network calls; the existing 401 test is repurposed as the success-with-key case
- README.md (documents `COHERENCE_EMBED_URL`/MODEL), coherence/explain/catalog.py and CHANGELOG.md document the new `COHERENCE_EMBED_API_KEY` variable
  - instruction: add a `COHERENCE_EMBED_API_KEY` section next to `COHERENCE_EMBED_URL`/MODEL in README.md; mirror in coherence/explain/catalog.py; add a CHANGELOG.md entry per repo convention
  - honesty: docs mention the env var name and semantics only — no secret values or key material anywhere in the repo
- on a 401/403 the EmbedUnavailable message must name `COHERENCE_EMBED_API_KEY` as an actionable hint alongside `COHERENCE_EMBED_URL`/MODEL (today it names only URL/MODEL — coherence/meaning/embed.py HTTPStatusError branch); the existing 401 test asserts the new hint
  - instruction: extend the HTTPStatusError branch message; update `test_401_response_raises_embed_unavailable_naming_env_vars` to also assert `COHERENCE_EMBED_API_KEY` in message
  - honesty: the 401/403 message names `COHERENCE_EMBED_API_KEY` and contains no key material; the updated test asserts both
- an empty or whitespace-only `COHERENCE_EMBED_API_KEY` is treated as unset (no Authorization header), matching the 'only when non-empty' rule; tested for both '' and '   '
  - instruction: parametrize the no-header test over unset, '', '   '
  - honesty: '' and whitespace-only values produce zero Authorization headers in the mock-transport request
- the key is applied per-request (headers= on client.post), never set on the httpx.Client: probe showed request-level headers win over client-level, and a caller-supplied client must keep its own configuration untouched
  - instruction: pass headers= to client.post only; test with a pre-built client carrying a sentinel header
  - honesty: a caller-supplied client's own headers are unmodified after `embed_texts` returns, and the request still carries the Bearer header
- the exit-2 actionable hints in coherence/cli/`_commands`/meaning.py (L51) and investiture.py (L51) and the explain catalog entries naming `COHERENCE_EMBED_URL`/MODEL also mention `COHERENCE_EMBED_API_KEY`, so an auth failure points at the right knob
  - instruction: edit meaning.py/investiture.py L51 hint strings and the catalog embed entries; grep the repo for accidental key values
  - honesty: help text and catalog entries mention the variable name only — never a value

## Honesty conditions

- the shipped behavior is exactly: `COHERENCE_EMBED_API_KEY` unset => no Authorization header (unchanged); set => 'Authorization: Bearer <key>' sent to {`COHERENCE_EMBED_URL`}/embeddings
- `build_frame` output and the frame JSON never contain the API key — verified by a test asserting no secret material in provenance
- a user setting `COHERENCE_EMBED_API_KEY` to the gateway key gets 200 from localhost:8001 /v1/embeddings; without it, 401
- reading coherence/meaning/embed.py confirms no auth header and no key resolver exist today
- with the env var set, requests carry Authorization: Bearer <key>; unset leaves the request identical to pre-change (no header)
- pytest suite passes including the new header tests; live gateway returns 200 with a key and 401 without
- no exception path exposes the Authorization header value: verified by a test that inspects EmbedUnavailable.`__cause__` (when present) and the formatted traceback for the fake key
- a key containing \r or \n never reaches client.post; the resolver raises EmbedUnavailable (exit 2) naming the variable instead

## Success signals

- an offline MockTransport test proves the Bearer header is present when `COHERENCE_EMBED_API_KEY` is set and absent when unset; a live gateway call returns 200 with a key and 401 without one; the full test suite passes
  - instruction: run pytest (full suite) green; then the live gateway 200/401 check above

## Scope / boundaries

- frames/provenance.py `build_frame` records only `embedding_model` + `embedding_endpoint` (via `_embed_model`/`_embed_url`); the API key must never enter the frame — provenance is the semantic gauge, not a credential store
  - instruction: keep `_embed_api_key` out of `build_frame`; add a test that asserts the frame JSON contains no `COHERENCE_EMBED_API_KEY` value
- the wrapped exception must not leave the key reachable: httpx.HTTPStatusError.request.headers retains the Authorization header (probe: exc.request.headers.get('authorization') returns the key), and `embed_texts` chains it via 'from exc' — on 401/403 do not chain the raw status error (or strip its request), so no consumer inspecting `__cause__` can read the secret
  - instruction: on 401/403 re-raise without 'from exc' (or chain a sanitized error); add a test asserting the fake key string appears nowhere in str()/traceback of the raised EmbedUnavailable
- a key containing CR/LF or other control characters must never be sent as a header value (header injection); httpx does not reliably reject it under MockTransport (probe posted 'Bearer bad\nkey' without raising) — the resolver rejects or strips control characters before building the header
  - instruction: validate the key in `_embed_api_key`/`embed_texts`: reject control characters before header construction; test with 'bad\nkey'

## Non-goals

- the sibling colleague/lobes package (lobes.`embed_env` injects `COHERENCE_EMBED_URL`/MODEL) is a separate repo, NOT changed by this PR; wiring the key through it is a follow-up

## Scope exploration

- `s1` — `coherence/meaning/embed.py`: `embed_texts` (L79-118) POSTs {model,input} to {`COHERENCE_EMBED_URL`}/embeddings with no auth; resolvers `_embed_url`/`_embed_model`/`_embed_timeout` read env at call time — this is the single injection point for a `COHERENCE_EMBED_API_KEY` -> Authorization: Bearer header
  - seeds: `c2`
- `s2` — `coherence/frames/provenance.py`: `build_frame` (L107-113) assembles only `embedding_model` + `embedding_endpoint` from `_embed_model`/`_embed_url`; a new `_embed_api_key` resolver must stay OUT of the frame so no secret is recorded
  - seeds: `c3`
- `s3` — `tests/test_meaning_embed.py`: offline httpx.MockTransport harness; `_clear_env` clears URL+MODEL only — add `COHERENCE_EMBED_API_KEY` to it and assert the Bearer header present/absent; existing `test_401` path is the success-with-key case
  - seeds: `c4`
- `s4` — `README.md + coherence/explain/catalog.py + CHANGELOG.md`: README documents `COHERENCE_EMBED_URL`/MODEL and the lobes embedder role (~L177-186); explain/catalog.py and CHANGELOG.md describe the embed dependency — all three need the new `COHERENCE_EMBED_API_KEY` var
  - seeds: `c5`
- `s5` — `colleague/lobes (sibling repo)`: lobes.`embed_env` (colleague package) injects `COHERENCE_EMBED_URL`/MODEL from the mesh and colleague.coherence shells out to this CLI — wiring a key through it is a separate repo/PR, not this one
  - seeds: `c6`
- `s6` — `challenge pass / logging lens: coherence/meaning/ + cli/_errors.py`: no logging module or print of request state anywhere in the embed path — nothing logs headers; clean pass, residual risk only if a future change adds request logging
- `s7` — `challenge pass / concurrency lens: embed_texts`: stateless function; env read at call time; no shared mutable state or file writes — clean pass
- `s8` — `challenge pass / reversibility lens: env-config`: rollback = unset `COHERENCE_EMBED_API_KEY`; requests return byte-identical to pre-change (c11/h7) — clean pass, no migration or state to undo
- `s9` — `challenge pass / adjacent-systems lens: eidetic package`: embed.py docstring says the client 'mirrors eidetic's embed gear' — eidetic is a separate package with its own embed client and `EIDETIC_EMBED_MODEL`; giving it key support is a follow-up PR, out of scope here

## Decisions

- Auth scheme: fixed 'Authorization: Bearer <key>' — OpenAI-compatible; covers the mesh gateway and Google's OpenAI-compat /v1/embeddings endpoint
- Secret source: `COHERENCE_EMBED_API_KEY` read from the environment, mirroring `COHERENCE_EMBED_URL`/MODEL/TIMEOUT

## Open parks

- [unknown_nonblocking] non-Bearer auth schemes on other OpenAI-compatible embed servers (e.g. x-api-key style) are out of scope per decision c7; residual risk if a future consumer points `COHERENCE_EMBED_URL` at such a server
