# P4-C Stage 1B — Controlled Dependency Acquisition: Protocol Acceptance Final Report

- **Task ID**: `P4-C-STAGE1B-CONTROLLED-DEPENDENCY-ACQUISITION`
- **Generated (ISO 8601, +08:00)**: 2026-12-25T07:53:13+08:00
- **Experiment directory**: `/tmp/p4c-stage1b`
- **Project root (read-only)**: `/home/user/personal-cloud` — no file, venv, database or service under this path was created, modified, installed, upgraded or uninstalled during the whole stage.
- **Python / platform**: Python 3.12.11 (CPython, Clang 20.1.4), interpreter `/opt/python3.12/bin/python3`; architecture x86_64; OS Ubuntu 22.04.5 LTS; kernel `6.6.95.bck.4-rc6-amd64`; glibc 2.35 (Ubuntu GLIBC 2.35-0ubuntu3.15). Source: `requirements/runtime-info.txt`.
- **Isolated venv**: `/tmp/p4c-stage1b/venv` (`include-system-site-packages = false`); pip 25.0.1.
- **Read-only declaration**: all accesses to `/home/user/personal-cloud` were `ls`/`cat`/`sha256sum`/read-only sqlite/`ps`/`ss`; no write, no install, no migration, no signal was issued.
- **Evidence basis**: every number, hash, version, exit code and verdict below traces to a file under `/tmp/p4c-stage1b` listed in the relevant section. Items without evidence are marked **Unverified**; nothing was inferred from SDK source, model memory or third-party blog.

> **Scope disclaimer (read before any verdict)**
>
> 1. Downloading from an official source does **not** establish supply-chain trust; the artifacts were fetched from PyPI and matched PyPI metadata digests, but no malware audit, vulnerability scan, provenance attestation or SBOM cross-check against upstream VCS was performed.
> 2. SHA-256 equality with PyPI metadata does **not** prove the dependency is secure; a compromised upstream release can carry a matching digest.
> 3. A successful offline install into an isolated venv does **not** prove compatibility with the formal shared venv or with the formal FastAPI services.
> 4. Local loopback transport success does **not** prove interoperability with a real third-party MCP server.

## 1. Executive Summary

### 1.1 Two-level verdict

| Level | Verdict | Basis |
|---|---|---|
| Isolated experiment scope (controlled acquisition, offline install, isolated transport smoke/edge tests inside `/tmp/p4c-stage1b`) | **GO** | 29/29 wheels match official PyPI SHA-256; offline `--require-hashes` install exit 0; `pip check` exit 0; 39/39 transport cases pass; formal project protection baseline intact at both start and end. Evidence: `reports/agent-a-summary.json`, `reports/agent-d-summary.json`, `reports/protection-verification-end.json`. |
| Formal environment direct adoption (installing `mcp`/`fastmcp`/`httpx` into the shared formal venv, running the MCP service against formal code) | **No-Go — requires a dedicated independent venv and further verification** | Formal shared venv currently has 21 packages and lacks httpx/mcp/fastmcp; mcp chain introduces httpx, httpx-sse, sse-starlette, jsonschema, pydantic-settings, pyjwt[crypto] and others; framework-stack cross constraints on starlette/anyio/pydantic/uvicorn remain to be measured at runtime; no formal-env smoke test was executed. Evidence: `reports/formal-compatibility-analysis.md`, `reports/agent-c-summary.json`. |

### 1.2 Key measured facts

- Resolved wheels: **29**; quarantined files: **0**; sdist-only blocked items: **0**. Evidence: `reports/agent-a-summary.json` (`quarantine_count: 0`), `sbom/hash-verification.json`.
- Offline install exit code: **0**; installed packages per `pip freeze`: **29**. Evidence: `logs/offline-install.log`, `requirements/pip-freeze.txt`.
- `pip check` exit code: **0**, output `No broken requirements found.` Evidence: `logs/pip-check.log`.
- Import check: **16** modules resolved inside the isolated venv; modules resolved outside the venv: **0**; `websockets` absent by design (optional `ws` extra not installed). Evidence: `logs/import-check.log`, `reports/agent-a-summary.json` (`import_check.outside_venv_count: 0`).
- Transport tests: **39** cases total (F stdio **17**, G Streamable HTTP **22**); PASS **39**, FAIL **0**, BLOCKED **0**, UNVERIFIED **0**. Evidence: `reports/agent-d-summary.json` (`counts`), `tests/results/combined-results.json`.
- Protection baseline: start 72/72 and 94/94 files matched; end 72/72 and 94/94 matched; formal venv 21 = 21 packages, no added/removed; database row counts unchanged; anomalies `[]`. Evidence: `reports/protection-verification-start.md`, `reports/protection-verification-end.json`.

### 1.3 Specification generation-gap risk

The installed SDK `mcp 1.30.0` implements an earlier protocol revision. The local specification copy under `spec/2026-07-28/` is the newer revision; the previous revision remains archived at `spec/2025-11-25/`. The newer revision removed the `initialize` / `notifications/initialized` handshake and the protocol-level session (`Mcp-Session-Id`). SDK behavior observed in the transport harness is **not** recorded as evidence of 2026-07-28 conformance. Detail: Section 10 and Section 18.

## 2. Network Access Scope and Record

### 2.1 Allowed domains

| Purpose | Allowed host(s) | Evidence |
|---|---|---|
| Package metadata and wheel artifacts | `pypi.org`; wheel artifact host `files.pythonhosted.org` (recorded as `official_url` per package) | `logs/network-access.log`, `sbom/package-origin-manifest.json` |
| Specification discovery and raw Markdown | `github.com/modelcontextprotocol`; `raw.githubusercontent.com/modelcontextprotocol`; official site `modelcontextprotocol.io` (returned 503, see 2.4) | `logs/spec-fetch.log`, `spec/spec-manifest.json` (`allowed_hosts`) |

No third-party mirror/CDN, no proxy environment variable (`http_proxy`/`https_proxy`/`HTTP_PROXY`/`HTTPS_PROXY` were unset before each pip/curl command), no `--trusted-host`, no `api.github.com` request, and no third-party MCP documentation site, blog or mirror was contacted. TLS certificate verification retained at default; `-k`/`--insecure` was never used. Evidence: `requirements/runtime-info.txt` (`allowed_network`), `logs/pip-download-mcp.log`, `logs/spec-fetch.log`.

### 2.2 Package metadata request summary

`logs/network-access.log` records **31** metadata GETs to `pypi.org`, all HTTP 200 (mcp version list, mcp 1.30.0, fastmcp 2.14.7, and one JSON per resolved wheel). Wheel bytes themselves are served from `files.pythonhosted.org`; per-file `official_url`, `local_sha256`, `metadata_sha256`, `hash_match`, `fetched_at` are in `sbom/package-origin-manifest.json` (count **29**).

### 2.3 TLS and proxy compliance

- SSL context: default Python `urllib` context retained; no certificate disabling.
- Proxy: environment proxy variables explicitly unset in the download command (`env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY`); evidence: `logs/pip-download-mcp.log`, `logs/pip-download-fastmcp-eval.log`.
- Index: `https://pypi.org/simple` only; no extra index, no find-links to a remote mirror.

### 2.4 modelcontextprotocol.io 503 fact (no overreach)

| Time (ISO 8601 +08:00) | URL | HTTP | Bytes | SHA-256 |
|---|---|---|---:|---|
| 2026-12-25T07:19:18+08:00 | `https://modelcontextprotocol.io/specification` | 503 | 91 | `2f85832e31ca57711e6107af6b142363351ae516adb71c69afc643fac26be7f6` |
| 2026-12-25T07:19:24+08:00 | `https://modelcontextprotocol.io/` | 503 | 91 | `2f85832e31ca57711e6107af6b142363351ae516adb71c69afc643fac26be7f6` |
| 2026-12-25T07:19:30+08:00 | `https://modelcontextprotocol.io/specification/2026-07-28` | 503 | 91 | `2f85832e31ca57711e6107af6b142363351ae516adb71c69afc643fac26be7f6` |
| 2026-12-25T07:24:15+08:00 | `https://modelcontextprotocol.io/specification` | CURL_ERR_52 (empty reply) | 0 | `n/a(empty-reply)` |

The 503 body is envoy upstream connect timeout; no redirect occurred; final URL equals request URL. Raw bytes retained under `spec/raw/site-specification.html`, `spec/raw/site-root.html`, `spec/raw/site-20260728.html`. The site-declared current-version banner could therefore not be read and is marked **Unverified**; the current revision was determined from the authoritative public GitHub repository release tag, not from the website banner. Evidence: `reports/spec-acquisition-report.md` §1, §2.1; `spec/spec-manifest.json` (`official_site_status`).

### 2.5 No unauthorized access

The log contains no request to a host outside the allowed list; no authenticated endpoint, no credential-bearing request, no outbound business API call was made from this stage. The `httpx` resolved in Section 3 backs SDK internal transport only; the application outbound gateway HTTP client is a separate design decision and was not installed or exercised here.

## 3. Dependency Source Verification

### 3.1 `mcp==1.30.0` PyPI metadata

Requested `https://pypi.org/pypi/mcp/1.30.0/json` with the default SSL context; evidence: `logs/network-access.log` line 2; metadata record `downloads/meta/` and `reports/agent-a-summary.json` (`mcp`).

| Field | Value |
|---|---|
| Package / Version | `mcp` / `1.30.0` |
| Requires-Python | `>=3.10` |
| License | `MIT` (License-Expression: none) |
| Requires-Dist total entries | 21 |
| Applicable direct dependencies on cp312 / Linux / no extras | 13 (see below) |
| Summary | Model Context Protocol SDK |

Applicable Requires-Dist constraints (excluded: `pywin32` win32-only marker; `python_version >= "3.14"` branches; `cli`, `rich`, `ws` extras):

- `anyio>=4.5`
- `httpx-sse>=0.4`
- `httpx<1.0.0,>=0.27.1`
- `jsonschema>=4.20.0`
- `pydantic-settings>=2.5.2`
- `pydantic<3.0.0,>=2.11.0`
- `pyjwt[crypto]>=2.10.1`
- `python-multipart>=0.0.9`
- `sse-starlette>=1.6.1`
- `starlette>=0.27`
- `typing-extensions>=4.9.0`
- `typing-inspection>=0.4.1`
- `uvicorn>=0.31.1`

Released files: wheel `mcp-1.30.0-py3-none-any.whl` (py3, Requires-Python >=3.10, SHA-256 `666edb5009503e1047c9d60346a756f94b261f05cc2625f23d41c728ffc484d0`); sdist `mcp-1.30.0.tar.gz` (SHA-256 `445414625fce5c295faa505bb11bacece661ab6f4028d57c935db57820b7a3e4`). The sdist was **not** downloaded or built; only wheels entered the wheelhouse. Evidence: `reports/dependency-pipeline-report.md` §3.1.

### 3.2 Candidate evaluation: standalone `fastmcp==2.14.7`

| Field | Value |
|---|---|
| Version | 2.14.7 |
| Requires-Python | `>=3.10` |
| License-Expression | Apache-2.0 |
| Dependency on SDK | `mcp<2.0,>=1.24.0` (wrapper layer, not an SDK replacement) |
| Wheels in main resolved set | 29 |
| Wheels in fastmcp evaluation set | 80 |
| Shared packages | 29 |
| fastmcp-only extra packages | 51 |
| Shared packages with differing versions | 0 |

Evidence that the official SDK already provides a FastMCP server class (inspected inside the wheel without installing): bundled directory `mcp/server/fastmcp/`; `mcp/server/fastmcp/__init__.py` exports `FastMCP`, `Context`, `Image`, `Audio`, `Icon`. `FastMCP` is not re-exported from top-level `mcp/__init__.py`; import path is `from mcp.server.fastmcp import FastMCP`.

Constraint overlap check from Requires-Dist evidence: fastmcp pins `uvicorn>=0.35`; mcp pins `uvicorn>=0.31.1`; resolved uvicorn 0.58.0 satisfies both. fastmcp mandates `websockets>=15.0.1`; in mcp, `websockets` exists only behind the optional `ws` extra and was not installed in this scheme. fastmcp has no direct starlette requirement; starlette arrives transitively through mcp. No direct version clash was found in the resolved shared set (shared versions identical).

**Conclusion: standalone `fastmcp` is not adopted.** It adds 51 extra packages (including authlib, fakeredis+redis+lupa, pydocket, keyring, rich, websockets, openapi-pydantic, cyclopts and their transitive closure) for functionality the bundled `mcp.server.fastmcp` already covers. The standalone package will be revisited only if a feature unavailable in the SDK wrapper is later required. Evidence: `reports/agent-a-summary.json` (`fastmcp`), `logs/pip-download-fastmcp-eval.log`, `reports/dependency-pipeline-report.md` §3.3.

### 3.3 Candidate check: `httpx`

| Source | Requires-Dist on httpx |
|---|---|
| mcp 1.30.0 | `httpx<1.0.0,>=0.27.1` |
| fastmcp 2.14.7 | `httpx>=0.28.1` |
| Resolved in main set | **httpx 0.29.0** (satisfies both constraints) |

Scope distinction: the pinned httpx backs MCP protocol transport inside the SDK (client sessions, Streamable HTTP, SSE via `httpx-sse`). It is internal SDK machinery. The application outbound gateway HTTP client (calls to external business APIs) is a separate design decision; choosing a different client at the business layer does not change this lock. Evidence: `reports/agent-a-summary.json` (`httpx`), `reports/dependency-pipeline-report.md` §3.4.

## 4. Wheelhouse Inventory (29 wheels)

Verified wheels copied to `wheelhouse/` preserving original filenames; local and wheelhouse hashes match. Full per-file SHA-256 and official URL: `sbom/package-origin-manifest.json`; machine-readable verification: `sbom/hash-verification.json`.

| # | Package | Version | Wheel filename | Python tag | Platform tag | Hash (first 16) |
|---:|---|---|---|---|---|---|
| 1 | annotated-types | 0.8.0 | `annotated_types-0.8.0-py3-none-any.whl` | py3 | any | `f072f4d804ea359e…` |
| 2 | anyio | 4.16.0 | `anyio-4.16.0-py3-none-any.whl` | py3 | any | `c66ae634e0b82283…` |
| 3 | attrs | 26.1.0 | `attrs-26.1.0-py3-none-any.whl` | py3 | any | `c647aa4a12dfbad9…` |
| 4 | certifi | 2026.11.20 | `certifi-2026.11.20-py3-none-any.whl` | py3 | any | `7422df25243767b9…` |
| 5 | cffi | 2.1.1 | `cffi-2.1.1-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl` | cp312 | manylinux2014_x86_64.manylinux_2_17_x86_64 | `c1453022f490d245…` |
| 6 | click | 8.5.1 | `click-8.5.1-py3-none-any.whl` | py3 | any | `8bb5376d20069503…` |
| 7 | cryptography | 51.0.1 | `cryptography-51.0.1-cp311-abi3-manylinux_2_34_x86_64.whl` | cp311 | manylinux_2_34_x86_64 | `17805e0fa1d90997…` |
| 8 | h11 | 0.16.0 | `h11-0.16.0-py3-none-any.whl` | py3 | any | `63cf8bbe7522de3b…` |
| 9 | httpcore | 1.0.9 | `httpcore-1.0.9-py3-none-any.whl` | py3 | any | `2d400746a40668fc…` |
| 10 | httpx | 0.29.0 | `httpx-0.29.0-py3-none-any.whl` | py3 | any | `6734dcf742ced6e8…` |
| 11 | httpx-sse | 0.4.3 | `httpx_sse-0.4.3-py3-none-any.whl` | py3 | any | `0ac1c9fe3c0afad2…` |
| 12 | idna | 3.22 | `idna-3.22-py3-none-any.whl` | py3 | any | `31a31af1332d7100…` |
| 13 | jsonschema | 4.26.0 | `jsonschema-4.26.0-py3-none-any.whl` | py3 | any | `d489f15263b8d200…` |
| 14 | jsonschema-specifications | 2025.9.1 | `jsonschema_specifications-2025.9.1-py3-none-any.whl` | py3 | any | `98802fee3a11ee76…` |
| 15 | mcp | 1.30.0 | `mcp-1.30.0-py3-none-any.whl` | py3 | any | `666edb5009503e10…` |
| 16 | pycparser | 3.12 | `pycparser-3.12-py3-none-any.whl` | py3 | any | `a076f3f489b39b43…` |
| 17 | pydantic | 2.14.4 | `pydantic-2.14.4-py3-none-any.whl` | py3 | any | `653a2ad9f6d88585…` |
| 18 | pydantic_core | 2.50.5 | `pydantic_core-2.50.5-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl` | cp312 | manylinux2014_x86_64.manylinux_2_17_x86_64 | `470bbc2495367f60…` |
| 19 | pydantic-settings | 2.16.4 | `pydantic_settings-2.16.4-py3-none-any.whl` | py3 | any | `4847e7bee4579e8c…` |
| 20 | PyJWT | 2.15.1 | `pyjwt-2.15.1-py3-none-any.whl` | py3 | any | `42d59d631f7768a1…` |
| 21 | python-dotenv | 1.2.4 | `python_dotenv-1.2.4-py3-none-any.whl` | py3 | any | `42269a8a5b3fd54f…` |
| 22 | python-multipart | 0.0.37 | `python_multipart-0.0.37-py3-none-any.whl` | py3 | any | `d5b93904aa435d76…` |
| 23 | referencing | 0.37.0 | `referencing-0.37.0-py3-none-any.whl` | py3 | any | `381329a9f99628c9…` |
| 24 | rpds-py | 2026.12.2 | `rpds_py-2026.12.2-cp312-cp312-manylinux2014_x86_64.manylinux_2_17_x86_64.whl` | cp312 | manylinux2014_x86_64.manylinux_2_17_x86_64 | `766949b55603920e…` |
| 25 | sse-starlette | 4.0.1 | `sse_starlette-4.0.1-py3-none-any.whl` | py3 | any | `6541e721b83e1523…` |
| 26 | starlette | 1.11.2 | `starlette-1.11.2-py3-none-any.whl` | py3 | any | `90b90d0111f9dee1…` |
| 27 | typing-extensions | 4.16.0 | `typing_extensions-4.16.0-py3-none-any.whl` | py3 | any | `481caa481374e813…` |
| 28 | typing-inspection | 0.4.5 | `typing_inspection-0.4.5-py3-none-any.whl` | py3 | any | `bc210535442b39e1…` |
| 29 | uvicorn | 0.58.0 | `uvicorn-0.58.0-py3-none-any.whl` | py3 | any | `438461e63406d4d7…` |

Wheelhouse directory: `/tmp/p4c-stage1b/wheelhouse/` (29 files). Download staging: `/tmp/p4c-stage1b/downloads/`; quarantine: `/tmp/p4c-stage1b/downloads/quarantine/` (empty, 0 files).

## 5. SHA-256 Verification

For every wheel, package identity and version were read from the wheel's own `METADATA`; the matching PyPI release JSON was fetched; local SHA-256 was compared with `digests.sha256`. A mismatch would have been moved to `downloads/quarantine/` and barred from the wheelhouse.

| Metric | Value | Evidence |
|---|---:|---|
| Wheels verified | 29 | `sbom/hash-verification.json` (`results` length 29) |
| Local hash matches PyPI metadata | 29 / 29 | all `hash_match: true` |
| Quarantined files | 0 | `downloads/quarantine/` empty; `agent-a-summary.json` (`quarantine_count: 0`) |
| sdist-only blocked items | 0 | every resolved dependency provided a compatible wheel; no source build |

Per-package match record (local SHA-256 = metadata SHA-256) is listed in `reports/dependency-pipeline-report.md` §3.5 and stored verbatim in `sbom/hash-verification.json`; origin record with `official_url`, `fetched_at`, redirect host check `redirect_host_ok` is in `sbom/package-origin-manifest.json`.

**Caveat (repeat of Section 1 disclaimer):** hash equality confirms the downloaded artifact matches the digest published on the PyPI release page; it does not constitute a security audit, malware scan, or verification that the upstream release itself was produced by the project maintainers.

## 6. Complete Dependency Lock

### 6.1 `requirements/requirements.in` (direct application dependency)

```
# P4-C Stage 1B direct application dependency (main scheme)
# Generated by manual-agent; no extras pinned here.
mcp==1.30.0
```

Only `mcp==1.30.0` is pinned directly; fastmcp and httpx evaluation conclusions are recorded as notes, not pinned.

### 6.2 `requirements/requirements.lock` (full resolved direct + transitive set)

Exact `==` versions with `--hash=sha256:` fragments for `pip --require-hashes`; resolved on Python 3.12, Linux x86_64, glibc 2.35; generated 2026-12-25T07:26:24.625727+08:00. Count: **29** package lines.

```
annotated-types==0.8.0 --hash=sha256:f072f4d804ea359e4eaf198b1af7a8b0943881a87f31bb764f8bf219bb9419e0
anyio==4.16.0 --hash=sha256:c66ae634e0b8228396b801741beb3294326d4b6102f7bba4041c0dfb58c29026
attrs==26.1.0 --hash=sha256:c647aa4a12dfbad9333ca4e71fe62ddc36f4e63b2d260a37a8b83d2f043ac309
certifi==2026.11.20 --hash=sha256:7422df25243767b9877031a2248cb14d09ddac9beee846f4cef3d5c9191d488f
cffi==2.1.1 --hash=sha256:c1453022f490d2459a11819d83ad1d586e9ff65a12ac3e705ffebd46d3685dcf
click==8.5.1 --hash=sha256:8bb5376d2006950386f8c6427613334a2acadc5f559cb80e638d00b4df957e37
cryptography==51.0.1 --hash=sha256:17805e0fa1d90997b0841d4091e7f96b333af9ad5807f6dfee3ea2e630f5ed54
h11==0.16.0 --hash=sha256:63cf8bbe7522de3bf65932fda1d9c2772064ffb3dae62d55932da54b31cb6c86
httpcore==1.0.9 --hash=sha256:2d400746a40668fc9dec9810239072b40b4484b640a8c38fd654a024c7a1bf55
httpx==0.29.0 --hash=sha256:6734dcf742ced6e8018e45d3f9f7728975b6b3e1085a24f3e2c056069d858bd1
httpx-sse==0.4.3 --hash=sha256:0ac1c9fe3c0afad2e0ebb25a934a59f4c7823b60792691f779fad2c5568830fc
idna==3.22 --hash=sha256:31a31af1332d71003834bba75d6ace36b5c68932a27e803d745d3fb0e78988e4
jsonschema==4.26.0 --hash=sha256:d489f15263b8d200f8387e64b4c3a75f06629559fb73deb8fdfb525f2dab50ce
jsonschema-specifications==2025.9.1 --hash=sha256:98802fee3a11ee76ecaca44429fda8a41bff98b00a0f2838151b113f210cc6fe
mcp==1.30.0 --hash=sha256:666edb5009503e1047c9d60346a756f94b261f05cc2625f23d41c728ffc484d0
pycparser==3.12 --hash=sha256:a076f3f489b39b43ed13563a1dafe42447445bec2e294154ec5c57fcdda4c85e
pydantic==2.14.4 --hash=sha256:653a2ad9f6d8858529c77c72717d0ea991d6c6837fe683246b2f4b2bbfc3fadc
pydantic-core==2.50.5 --hash=sha256:470bbc2495367f60d3ca849a8039e4c164701d10637e7743f4427d92651bdb6d
pydantic-settings==2.16.4 --hash=sha256:4847e7bee4579e8cc3c74beb22e462807270811e6aaadb4d07271a481e9daa75
pyjwt==2.15.1 --hash=sha256:42d59d631f7768a1028a64c7ff581a9bf7519804daf91fc5b6c56e30eec5e193
python-dotenv==1.2.4 --hash=sha256:42269a8a5b3fd54ffa6f3d84b18abed50064717576b4ecf03dc4a55d8aa04fdc
python-multipart==0.0.37 --hash=sha256:d5b93904aa435d764f9fe8136daf870671aeaba51655be8c1112131bfe8369cd
referencing==0.37.0 --hash=sha256:381329a9f99628c9069361716891d34ad94af76e461dcb0335825aecc7692231
rpds-py==2026.12.2 --hash=sha256:766949b55603920e450a9f38025af80cedd35d0af0237162067d929efa82aa9f
sse-starlette==4.0.1 --hash=sha256:6541e721b83e15231fff916d9880249e60a857076ef4366e0006b379584074c5
starlette==1.11.2 --hash=sha256:90b90d0111f9dee1411d613b4a57efb31e6cd8c3f506efddd5f7b15dd32e1aa1
typing-extensions==4.16.0 --hash=sha256:481caa481374e813c1b176ada14e97f1f67a4539ce9cfeb3f350d78d6370c2e8
typing-inspection==0.4.5 --hash=sha256:bc210535442b39e1bf2805e0c7a17dfd6a4ace760c84c7f7d16245d23a6b1c39
uvicorn==0.58.0 --hash=sha256:438461e63406d4d7688c70cfe5b83ac9bbb3dae0554e653fe4d154c64665603e
```

Supporting lock artifacts:

| File | Purpose |
|---|---|
| `requirements/wheel-hashes.txt` | pip-compatible `pkg==ver --hash=sha256:<hex>` lines, lowercase normalized name. |
| `requirements/dependency-tree.txt` | Recursive tree: source package, Requires-Dist constraint, selected version, wheel filename; excluded marker/extra requirements listed for evidence. |
| `requirements/pip-freeze.txt` | Output of `pip freeze` inside the isolated venv (29 lines). |
| `requirements/runtime-info.txt` | Captured Python/arch/glibc/OS/venv configuration. |

## 7. SBOM

| Field | Value | Evidence |
|---|---|---|
| Format | CycloneDX 1.5, version 1 | `sbom/sbom.json` (`bomFormat`, `specVersion`) |
| Generator | `manual-agent-generated` | `sbom/sbom.json` (`metadata.generator`) |
| Coverage note | Isolated venv installed wheels only; not a claim of completeness beyond the installed set | `sbom/sbom.json` (`metadata.coverage`) |
| Component count | 29 | `sbom/sbom.json` (`components` length 29) |
| Component identifiers | name, version, PURL `pkg:pypi/<normalized>@<version>`, SHA-256 hash, license, scope `required` | each `components[]` entry |

SBOM file: `/tmp/p4c-stage1b/sbom/sbom.json`. Per-file origin manifest: `/tmp/p4c-stage1b/sbom/package-origin-manifest.json` (one record per downloaded file: package, version, filename, file_type, official_url, local_sha256, metadata_sha256, hash_match, platform_tag, python_tag, fetched_at ISO 8601 +08:00). Hash verification record: `/tmp/p4c-stage1b/sbom/hash-verification.json`.

The SBOM covers only the 29 wheels installed in the isolated venv; it does not enumerate the formal shared venv's 21 packages, any system Python package, or any dependency of a future standalone fastmcp installation.

## 8. License Inventory

License files were extracted from each wheel archive; primary license per package saved as `licenses/<normalized>-<version>-LICENSE.txt`; supplementary licenses (cryptography `LICENSE.APACHE`, `LICENSE.BSD`) retained alongside. Inventory: `licenses/license-inventory.md`.

### 8.1 License identifier distribution (29 components)

| License identifier | Count |
|---|---:|
| MIT | 15 |
| BSD-3-Clause | 9 |
| MPL-2.0 | 1 |
| MIT-0 | 1 |
| Apache-2.0 OR BSD-3-Clause | 1 |
| Apache-2.0 | 1 |
| PSF-2.0 | 1 |

### 8.2 Per-package license and source file

| Package | Version | License identifier | License file(s) | Source |
|---|---|---|---|---|
| annotated-types | 0.8.0 | MIT | `annotated-types-0.8.0-LICENSE.txt` | License-Expression |
| anyio | 4.16.0 | MIT | `anyio-4.16.0-LICENSE.txt` | License-Expression |
| attrs | 26.1.0 | MIT | `attrs-26.1.0-LICENSE.txt` | License-Expression |
| certifi | 2026.11.20 | MPL-2.0 | `certifi-2026.11.20-LICENSE.txt` | License metadata field |
| cffi | 2.1.1 | MIT-0 | `cffi-2.1.1-LICENSE.txt` | License-Expression |
| click | 8.5.1 | BSD-3-Clause | `click-8.5.1-LICENSE.txt` | License-Expression |
| cryptography | 51.0.1 | Apache-2.0 OR BSD-3-Clause | `cryptography-51.0.1-LICENSE.txt, cryptography-51.0.1-LICENSE.APACHE, cryptography-51.0.1-LICENSE.BSD` | License-Expression |
| h11 | 0.16.0 | MIT | `h11-0.16.0-LICENSE.txt` | License metadata field |
| httpcore | 1.0.9 | BSD-3-Clause | `httpcore-1.0.9-LICENSE.txt` | License-Expression |
| httpx | 0.29.0 | BSD-3-Clause | `httpx-0.29.0-LICENSE.txt` | License-Expression |
| httpx-sse | 0.4.3 | MIT | `httpx-sse-0.4.3-LICENSE.txt` | License metadata field |
| idna | 3.22 | BSD-3-Clause | `idna-3.22-LICENSE.txt` | License-Expression |
| jsonschema | 4.26.0 | MIT | `jsonschema-4.26.0-LICENSE.txt` | License-Expression |
| jsonschema-specifications | 2025.9.1 | MIT | `jsonschema-specifications-2025.9.1-LICENSE.txt` | License-Expression |
| mcp | 1.30.0 | MIT | `mcp-1.30.0-LICENSE.txt` | License metadata field |
| pycparser | 3.12 | BSD-3-Clause | `pycparser-3.12-LICENSE.txt` | License-Expression |
| pydantic | 2.14.4 | MIT | `pydantic-2.14.4-LICENSE.txt` | License-Expression |
| pydantic_core | 2.50.5 | MIT | `pydantic-core-2.50.5-LICENSE.txt` | License-Expression |
| pydantic-settings | 2.16.4 | MIT | `pydantic-settings-2.16.4-LICENSE.txt` | License-Expression |
| PyJWT | 2.15.1 | MIT | `pyjwt-2.15.1-LICENSE.txt` | License-Expression |
| python-dotenv | 1.2.4 | BSD-3-Clause | `python-dotenv-1.2.4-LICENSE.txt` | License metadata field |
| python-multipart | 0.0.37 | Apache-2.0 | `python-multipart-0.0.37-LICENSE.txt` | License-Expression |
| referencing | 0.37.0 | MIT | `referencing-0.37.0-LICENSE.txt` | License-Expression |
| rpds-py | 2026.12.2 | MIT | `rpds-py-2026.12.2-LICENSE.txt` | License-Expression |
| sse-starlette | 4.0.1 | BSD-3-Clause | `sse-starlette-4.0.1-LICENSE.txt` | License-Expression |
| starlette | 1.11.2 | BSD-3-Clause | `starlette-1.11.2-LICENSE.txt` | License-Expression |
| typing-extensions | 4.16.0 | PSF-2.0 | `typing-extensions-4.16.0-LICENSE.txt` | License-Expression |
| typing-inspection | 0.4.5 | MIT | `typing-inspection-0.4.5-LICENSE.txt` | License-Expression |
| uvicorn | 0.58.0 | BSD-3-Clause | `uvicorn-0.58.0-LICENSE.txt` | License-Expression |

License text directory: `/tmp/p4c-stage1b/licenses/`. No license was modified; the inventory records the license identifier as declared in wheel metadata or License-Expression, and the original license text file is retained per package for review.

## 9. MCP Official Specification Version and Local Copies

| Field | Value | Evidence |
|---|---|---|
| Spec version (`spec_version`) | `2026-07-28` | `spec/spec-manifest.json` |
| Release time (UTC) | 2026-07-28T16:47:49Z | GitHub Release tag page `…/releases/tag/2026-07-28`; `spec/spec-manifest.json` (`release_date_utc`) |
| Release time (UTC+8) | 2026-07-29T00:47:49+08:00 | `spec/spec-manifest.json` (`release_date_local`) |
| Official site entry | `https://modelcontextprotocol.io/specification` | site unreachable, see Section 2.4 |
| Site version banner status | **Unverified** (site 503 at acquisition) | `reports/spec-acquisition-report.md` §1 |
| Acquisition window | 2026-12-25T07:17:59+08:00 → 2026-12-25T07:24:09+08:00 | `reports/spec-acquisition-report.md` header |

### 9.1 Fetch statistics

| Category | Count | HTTP result | Evidence |
|---|---:|---|---|
| Logged requests total | 69 | — | `logs/spec-fetch.log`, `reports/spec-acquisition-report.md` §2 |
| HTTP 200 | 65 | success | same |
| Non-200 | 4 | 3 × HTTP 503; 1 × CURL_ERR_52 empty reply | Section 2.4 table |
| Specification Markdown originals (raw.githubusercontent.com) | 46 | all 200, no failure | `spec/2026-07-28/` (31 mdx) + `spec/2025-11-25/` (15 mdx) |
| GitHub directory / Release discovery HTML | 19 | all 200 (path discovery and version corroboration only, not specification text) | `spec/raw/tree-*.html`, `spec/raw/release-2026-07-28.html`, `spec/raw/releases.html` |
| Official site requests | 4 | 3 × 503 HTML retained; 1 empty reply | `spec/raw/site-*.html` |

### 9.2 Local copy layout

| Directory | Revision | Files | Evidence |
|---|---|---:|---|
| `/tmp/p4c-stage1b/spec/2026-07-28/` | Current revision | 31 `.mdx` | `spec-acquisition-report.md` §5.2; directory listing |
| `/tmp/p4c-stage1b/spec/2025-11-25/` | Prior revision archived for removed-topic cross-check | 15 `.mdx` | same |
| `/tmp/p4c-stage1b/spec/raw/` | Raw bytes: mdx, site 503 HTML, discovery HTML, response headers | — | `spec-acquisition-report.md` §5.2 |

Per-file SHA-256, byte size, source URL and fetched time are recorded in `spec/spec-manifest.json` (`acquisition_records`, `topics`) and enumerated with hash prefixes in `reports/spec-acquisition-report.md` §5.3; the index Markdown of the current revision carries SHA-256 `4264ce1bd5108dcf1d1622d03732f2…` (5844 bytes, fetched 2026-12-25T07:19:43+08:00) and the prior revision index `cbed0305607471945be08e0fcda8f8…` (5419 bytes, fetched 2026-12-25T07:20:47+08:00).

Version determination process: the official site was unreachable; browsing the GitHub repository default branch `main` under `docs/specification/` showed dated directories `2024-11-05`, `2025-03-26`, `2025-06-18`, `2025-11-25`, `2026-07-28`, plus `draft`; the latest dated revision `2026-07-28` matches release tag `2026-07-28`. The `draft` directory was not adopted as a specification version. Evidence: `reports/spec-acquisition-report.md` §1.1.

## 10. Specification Compliance Matrix (10 Topics)

Evidence source: raw Markdown of the specification repository only; no SDK source code or memory was used to fill requirements. Status legend: **Verified** = normative original Markdown fetched to a local file with quote and section recorded in `spec-manifest.json`; **Unverified** = original text could not be obtained, and the requirement must NOT be reconstructed from SDK code or prior knowledge.

| # | Topic | Spec source (file + section) | Local evidence / status |
|---:|---|---|---|
| 1 | Initialization | `2026-07-28/basic/versioning.mdx` § Backward Compatibility with Initialization-Based Versions (`#backward-compatibility-with-initialization-based-versions`) | Verified. Legacy clients open with an `initialize` request (protocol version, capabilities, implementation info) then an `initialized` notification; the modern revision has no initialization handshake. Supplement: `2025-11-25/basic/lifecycle.mdx` § Initialization. |
| 2 | Lifecycle | `2026-07-28/basic/index.mdx` § Statelessness (`#statelessness`) | Verified. Every request self-contains version, capabilities and identity; servers MUST NOT rely on prior requests; cross-request state must pass via explicit identifiers. |
| 3 | JSON-RPC | `2026-07-28/basic/index.mdx` § Messages (`#messages`) | Verified. Requests carry a non-null unique id; responses echo the id; error responses carry code/message/data; notifications have no id. Supplement: `2026-07-28/schema.mdx` § JSON-RPC. |
| 4 | Tools | `2026-07-28/server/tools.mdx` § User Interaction Model (`#user-interaction-model`) | Verified. Servers advertise callable tools with name, description and input JSON schema; clients list and invoke them; tool results carry structured content; list changes can be notified. |
| 5 | stdio | `2026-07-28/basic/transports/stdio.mdx` § Sending Messages (`#sending-messages`) | Verified. Client spawns the server subprocess; one newline-delimited JSON-RPC message per line over stdin/stdout; stderr carries logs only; termination and unexpected failure handled per stdio rules. |
| 6 | Streamable HTTP | `2026-07-28/basic/transports/streamable-http.mdx` § Security & Endpoint (`#security--endpoint`) | Verified. One MCP HTTP endpoint accepting POST; each request/notification sent as its own POST; per-request JSON or SSE response stream; security and header validation per this transport binding. |
| 7 | Session | `2026-07-28/basic/transports/streamable-http.mdx` § Earlier Streamable HTTP Revisions (`#earlier-streamable-http-revisions`) | Verified. Removed in the current revision: no session id issued or echoed; legacy revisions bound stateful sessions to an `Mcp-Session-Id` header established at initialization. Supplement: `2025-11-25/basic/transports.mdx` § Session Management. |
| 8 | Error Handling | `2026-07-28/basic/index.mdx` § Error Responses (`#error-responses`) | Verified. Failures return JSON-RPC error responses with integer code, message and optional data; standard and MCP reserved code ranges used as specified. |
| 9 | Cancellation | `2026-07-28/basic/patterns/cancellation.mdx` § Cancellation Flow (`#cancellation-flow`) | Verified. In-progress requests may be cancelled; cancellation references the target request id; servers should stop work and free resources; unknown/completed/malformed cancellation notifications are ignored; timeouts enforced. |
| 10 | Notifications | `2026-07-28/basic/index.mdx` § Notifications (`#notifications`) | Verified. One-way ID-less JSON-RPC messages; no response allowed; used for progress, logging, list-change and subscription acknowledgements. Supplement: `2026-07-28/schema.mdx` § Notifications. |

### 10.1 SDK revision gap (must not be presented as new-spec compliance)

| Aspect | SDK 1.30.0 observed behavior | 2026-07-28 revision |
|---|---|---|
| Initialization handshake | `initialize` request + `notifications/initialized` notification | Handshake removed; version and capabilities travel per request in `_meta`. |
| Protocol-level session | `mcp-session-id` header issued on initialize; echoed; terminated by DELETE | Protocol-level sessions and the header removed; servers expose cross-call state as explicit handles. |
| Statelessness | State retained per session across POST calls | Protocol defined as stateless. |

Per the test mandate, SDK behaviors above are **not** treated as evidence of 2026-07-28 conformance; the newer spec was not used to back-derive how the SDK must behave, and SDK behavior was not presented as new-spec compliant. Conformance against the 2026-07-28 revision remains out of scope for this transport harness. Evidence: `reports/transport-test-report.md` §9, `spec/spec-compliance-matrix.md` (Removed-in-revision notes).

Removed-topic archive evidence: Initialization handshake removed in 2026-07-28, legacy definition at `spec/2025-11-25/basic/lifecycle.mdx` § Initialization; protocol-level session / `Mcp-Session-Id` removed in 2026-07-28, legacy definition at `spec/2025-11-25/basic/transports.mdx` § Session Management.

## 11. Isolated venv Installation Result

| Field | Value | Evidence |
|---|---|---|
| venv path | `/tmp/p4c-stage1b/venv` | `requirements/runtime-info.txt`, `venv/pyvenv.cfg` |
| Created by | `/opt/python3.12/bin/python3 -m venv /tmp/p4c-stage1b/venv` | `venv/pyvenv.cfg` (`command`) |
| Include system site packages | `false` | `venv/pyvenv.cfg` |
| venv Python version | 3.12.11 | `venv/pyvenv.cfg` (`version`) |
| Install command | `/tmp/p4c-stage1b/venv/bin/pip install --no-index --find-links=/tmp/p4c-stage1b/wheelhouse --require-hashes -r /tmp/p4c-stage1b/requirements/requirements.lock` | `logs/offline-install.log` |
| Install exit code | 0 | `logs/offline-install.log` (`Successfully installed …`, 29 packages) |
| Installed packages (`pip freeze`) | 29 | `requirements/pip-freeze.txt` |

`pyvenv.cfg` contents:

```
home = /opt/python3.12/bin
include-system-site-packages = false
version = 3.12.11
executable = /opt/python3.12/bin/python3.12
command = /opt/python3.12/bin/python3 -m venv /tmp/p4c-stage1b/venv
```

pip resolved every requirement from the local wheelhouse only; no index URL was contacted during install; hashes were verified by pip under `--require-hashes`. The formal project venv at `/home/user/personal-cloud/runtime/python-venv` was not read for packages during install and was not modified. Evidence: `reports/dependency-pipeline-report.md` §5.1–5.2.

## 12. `pip check` Result and Import Check

### 12.1 pip check

| Metric | Value | Evidence |
|---|---|---|
| Exit code | 0 | `logs/pip-check.log`, `agent-a-summary.json` (`pip_check.exit_code`) |
| Output | `No broken requirements found.` | `logs/pip-check.log` |

### 12.2 Import check

Every imported module's `__file__` was asserted to reside under `/tmp/p4c-stage1b/venv`; no global site-packages reference was observed.

| Module | Status | Version | Inside venv |
|---|---|---|---|
| `mcp` | imported | — | True |
| `mcp.server.stdio` | imported | — | True |
| `mcp.server.streamable_http` | imported | — | True |
| `mcp.server.streamable_http_manager` | imported | — | True |
| `pydantic` | imported | 2.14.4 | True |
| `pydantic_settings` | imported | 2.16.4 | True |
| `anyio` | imported | — | True |
| `httpx` | imported | 0.29.0 | True |
| `httpx_sse` | imported | 0.4.3 | True |
| `starlette` | imported | 1.11.2 | True |
| `sse_starlette` | imported | 4.0.1 | True |
| `uvicorn` | imported | 0.58.0 | True |
| `jsonschema` | imported | 4.26.0 | True |
| `jwt` | imported | 2.15.1 | True |
| `cryptography` | imported | 51.0.1 | True |
| `cffi` | imported | 2.1.1 | True |
| `websockets` | absent_by_design | — | None |

- Modules imported outside the venv: **0** (`outside_venv_count: 0`).
- `websockets` is absent **by design**: it belongs to mcp's optional `ws` extra, which this scheme does not install; no WebSocket transport is available here.

Evidence: `logs/import-check.log`, `logs/import-check-results.json`, `reports/agent-a-summary.json` (`import_check`).

## 13. stdio Test Results (Task F, real subprocess pipes)

Runner: `tests/run_stdio.py`; server: `tests/stdio_server.py`; shared helpers: `tests/common.py`. The runner opens a real subprocess via anyio and speaks newline-delimited raw JSON-RPC over byte pipes; stderr is drained separately to the runner log. Per-case request/response bytes are stored verbatim in JSONL transcripts with SHA-256 recorded in the result record (`sha256_of_transcript`).

Totals: F1 normal lifecycle **6**; F2 abnormal / edge communication **11**; family F PASS **17**, FAIL **0**. Evidence: `reports/agent-d-summary.json` (`by_family.F`).

### 13.1 F1 normal lifecycle

| Case | Result | Exit code | JSON-RPC error code | Tool isError | Evidence (result / transcript) |
|---|---|---:|---:|---|---|
| F1-01 | pass | — | — | — | `F1-01.json` / `F1-01.jsonl` |
| F1-02 | pass | — | — | — | `F1-02.json` / `F1-02.jsonl` |
| F1-03 | pass | — | — | — | `F1-03.json` / `F1-03.jsonl` |
| F1-04 | pass | — | — | False | `F1-04.json` / `F1-04.jsonl` |
| F1-05 | pass | — | — | True | `F1-05.json` / `F1-05.jsonl` |
| F1-06 | pass | 0 | — | — | `F1-06.json` / `F1-06.jsonl` |

### 13.2 F2 abnormal / edge communication

| Case | Result | Exit code | JSON-RPC error code | Tool isError | Evidence (result / transcript) |
|---|---|---:|---:|---|---|
| F2-01 | pass | — | — | — | `F2-01.json` / `F2-01.jsonl` |
| F2-02a | pass | — | — | — | `F2-02a.json` / `F2-02a.jsonl` |
| F2-02b | pass | — | — | — | `F2-02b.json` / `F2-02b.jsonl` |
| F2-02c | pass | — | — | — | `F2-02c.json` / `F2-02c.jsonl` |
| F2-03 | pass | — | -32602 | — | `F2-03.json` / `F2-03.jsonl` |
| F2-04 | pass | — | — | True | `F2-04.json` / `F2-04.jsonl` |
| F2-05 | pass | — | -32602 | — | `F2-05.json` / `F2-05.jsonl` |
| F2-06 | pass | 0 | — | — | `F2-06.json` / `F2-06.jsonl` |
| F2-07 | pass | 3 | — | — | `F2-07.json` / `F2-07.jsonl` |
| F2-08 | pass | — | 0 | False | `F2-08.json` / `F2-08.jsonl` |
| F2-09 | pass | — | -32602 | — | `F2-09.json` / `F2-09.jsonl` |

Key stdio findings (evidence: `reports/transport-test-report.md` §8, per-case result JSON):

- Lifecycle: `initialize` → `notifications/initialized` → `tools/list` → `tools/call` completes over a real subprocess pipe; the server exits with code 0 after stdin EOF (F1-01…F1-06, F2-06).
- Parse failures are emitted as a `notifications/message` error notification with no correlation id, rather than a tagged JSON-RPC error response (F2-01, F2-02a, F2-02c).
- Unknown methods are rejected by the ClientRequest union validation and surface as JSON-RPC -32602 (INVALID_PARAMS) instead of the spec-standard METHOD_NOT_FOUND -32601; this SDK deviation is recorded as-is, not normalized (F2-03, F2-05, F2-09).
- Tool execution failures produce `CallToolResult.isError=true` with error text; the server process stays alive (F1-05, F2-04).
- Abnormal server exit inside a tool (`os._exit(3)`) yields exit code 3 and no JSON-RPC response; stderr retained in the runner log (F2-07).
- Request cancellation: the server answers error `{code:0, message:"Request cancelled"}` and suppresses the duplicate response (F2-08).

## 14. Streamable HTTP Test Results (Task G, TCP loopback)

Runner: `tests/run_http.py`; two Starlette/uvicorn apps are built in-process (SSE mode `json_response=False`; JSON mode `json_response=True`), bound to loopback ephemeral ports; raw `httpx.AsyncClient(trust_env=False)` performs real HTTP requests. Headers, body, SSE events and session id are captured per case. HTTP binds `127.0.0.1` only on an OS-assigned high ephemeral port; fixed ports 18083/18084/18085 and ports below 1024 were not used.

Totals: G1 normal lifecycle **7**; G2 boundary and edge cases **15**; family G PASS **22**, FAIL **0**. Evidence: `reports/agent-d-summary.json` (`by_family.G`).

### 14.1 G1 normal lifecycle

| Case | Result | HTTP status | Content-Type | Session header | JSON-RPC error | Tool isError | Evidence |
|---|---|---:|---|---|---:|---|---|
| G1-01 | pass | 200 | text/event-stream | present | — | — | `G1-01.json` |
| G1-02 | pass | 202 | application/json | present | — | — | `G1-02.json` |
| G1-03 | pass | 200 | text/event-stream | present | — | — | `G1-03.json` |
| G1-04 | pass | 200 | text/event-stream | present | — | False | `G1-04.json` |
| G1-05 | pass | 200 | text/event-stream | present | — | True | `G1-05.json` |
| G1-06 | pass | 200 | application/json | present | — | — | `G1-06.json` |
| G1-07 | pass | 404 | application/json | absent | -32600 | — | `G1-07.json` |

### 14.2 G2 boundary and edge cases

| Case | Result | HTTP status | Content-Type | Session header | JSON-RPC error | Tool isError | Evidence |
|---|---|---:|---|---|---:|---|---|
| G2-01 | pass | 400 | application/json | present | -32700 | — | `G2-01.json` |
| G2-02 | pass | 400 | application/json | present | -32602 | — | `G2-02.json` |
| G2-03 | pass | 200 | text/event-stream | present | -32602 | — | `G2-03.json` |
| G2-04 | pass | 200 | text/event-stream | present | — | True | `G2-04.json` |
| G2-05 | pass | 400 | — | absent | — | — | `G2-05.json` |
| G2-06 | pass | 406 | application/json | present | -32600 | — | `G2-06.json` |
| G2-07 | pass | 200 | text/event-stream | present | — | — | `G2-07.json` |
| G2-08 | pass | 404 | application/json | absent | -32600 | — | `G2-08.json` |
| G2-09 | pass | 404 | application/json | absent | -32600 | — | `G2-09.json` |
| G2-10 | pass | — | — | — | — | — | `G2-10.json` |
| G2-11 | pass | 200 | application/json | present | — | — | `G2-11.json` |
| G2-12 | pass | 406 | application/json | present | -32600 | — | `G2-12.json` |
| G2-13 | pass | 400 | application/json | present | -32600 | — | `G2-13.json` |
| G2-14 | pass | — | — | — | — | — | `G2-14.json` |
| G2-15 | pass | — | — | — | — | — | `G2-15.json` |

Key HTTP findings (evidence: `reports/transport-test-report.md` §8):

- The initialize response is HTTP 200 `text/event-stream` and carries a `mcp-session-id` header; later responses echo the same id; DELETE terminates the session; a request after termination returns HTTP 404 "Session not found" (G1-01…G1-07).
- Accept negotiation: SSE-mode servers require Accept to list both `application/json` and `text/event-stream`, otherwise HTTP 406; JSON mode serves `application/json` directly (G2-06, G2-11, G2-12).
- Content-Type enforcement runs first in the security middleware: a non-JSON Content-Type is rejected with HTTP 400 plain text; the transport-level 415 check is not reached in this build (G2-05).
- Session validation: a missing request-side session id on a non-opening POST returns HTTP 400; an unknown/expired session id returns HTTP 404; an opening initialize without a session id admits a fresh session and mints a new id (G2-07, G2-08, G2-09, G2-13).
- GET opens a long-lived SSE stream; the client read times out while the server holds the stream open; this open-stream behavior is recorded as evidence rather than asserted to be a protocol conformance result (G2-10).
- Layer separation observed: invalid JSON → HTTP 400 with JSON-RPC -32700; invalid envelope → HTTP 400 -32602; unknown method over HTTP remains HTTP 200 SSE while carrying JSON-RPC -32602 — HTTP 200 does not imply protocol-level success (G2-01, G2-02, G2-03).

## 15. Error Channel Cross-Reference (Layered Matrix)

Each row separates the HTTP transport layer, the JSON-RPC protocol layer, the tool execution layer (`CallToolResult` / `isError`), and the session layer. **HTTP 200 may still carry a JSON-RPC error; a JSON-RPC error is not the same thing as a tool-layer `isError`; transport-level disconnects have no HTTP status at all.**

| Case | HTTP layer (status / header) | JSON-RPC layer (code / message) | Tool layer (CallToolResult / isError) | Session layer |
|---|---|---|---|---|
| G1-01 | HTTP 200; text/event-stream | no JSON-RPC error | isError=—; no tool result recorded | present |
| G1-02 | HTTP 202; application/json | no JSON-RPC error | no tool result | present |
| G1-03 | HTTP 200; text/event-stream | no JSON-RPC error | isError=—; — | present |
| G1-04 | HTTP 200; text/event-stream | no JSON-RPC error | isError=False; text content returned | present |
| G1-05 | HTTP 200; text/event-stream | no JSON-RPC error | isError=True; error text returned | present |
| G1-06 | HTTP 200; application/json | no JSON-RPC error | no tool result | present |
| G1-07 | HTTP 404; application/json | -32600: Session not found | no tool result | absent / closed-or-unknown |
| G2-01 | HTTP 400; application/json | -32700: Parse error | no tool result | present |
| G2-02 | HTTP 400; application/json | -32602: Validation error | no tool result | present |
| G2-03 | HTTP 200; text/event-stream | -32602: Invalid request parameters | no tool result | present |
| G2-04 | HTTP 200; text/event-stream | no JSON-RPC error | isError=True; error text returned | present |
| G2-05 | HTTP 400 (plain text Content-Type rejection) | no JSON-RPC error | no tool result | absent |
| G2-06 | HTTP 406; application/json | -32600: Not Acceptable | no tool result | present |
| G2-07 | HTTP 200; text/event-stream | no JSON-RPC error | isError=—; — | present |
| G2-08 | HTTP 404; application/json | -32600: Session not found | no tool result | absent |
| G2-09 | HTTP 404; application/json | -32600: Session not found | no tool result | absent |
| G2-10 | Transport: no response received | no JSON-RPC error | no tool result | absent |
| G2-11 | HTTP 200; application/json | no JSON-RPC error | isError=—; — | present |
| G2-12 | HTTP 406; application/json | -32600: Not Acceptable | no tool result | present |
| G2-13 | HTTP 400; application/json | -32600: Bad Request: Missing session ID | no tool result | present |
| G2-14 | Transport: no response received | no JSON-RPC error | no tool result | absent |
| G2-15 | Transport: no response received | no JSON-RPC error | no tool result | absent |

Error codes recorded in the harness: PARSE_ERROR -32700, INVALID_REQUEST -32600, METHOD_NOT_FOUND -32601, INVALID_PARAMS -32602, INTERNAL_ERROR -32603, CONNECTION_CLOSED -32000. Evidence: `tests/api-discovery.md`, `reports/transport-test-report.md` §3, §7.

## 16. Formal Environment Compatibility Analysis

### 16.1 Formal shared venv baseline (frozen, read-only recheck consistent)

| Package | Formal installed version | Candidate relation |
|---|---|---|
| fastapi | 0.168.4 | Not required by mcp; formal framework baseline. |
| starlette | 1.11.2 | mcp constraint `starlette>=0.27 (py<3.14)`: satisfied. |
| uvicorn | 0.58.0 | mcp `>=0.31.1` / fastmcp `>=0.35`: satisfied. |
| python-multipart | 0.0.37 | mcp `>=0.0.9`: satisfied. |
| websockets | 17.4 | mcp optional `ws` extra `>=15.0.1`: satisfied_optional_extra; fastmcp mandates it, but standalone fastmcp was not adopted. |
| anyio | 4.16.0 | mcp `>=4.5`: satisfied. |
| pydantic | 2.14.4 | mcp `<3.0.0,>=2.11.0`: satisfied. |
| pydantic_core | 2.50.5 | Transitive match; formal baseline retained. |
| httpx | not installed | Missing; would be introduced by the mcp chain. |
| mcp | not installed | Target direct dependency of this stage. |
| fastmcp | not installed | Evaluated, not adopted. |

Python 3.12.11 in the formal venv; `httpx`, `mcp`, `fastmcp` were all not installed at baseline and remained so at end-of-run. Evidence: `reports/formal-compatibility-analysis.md` §1, `reports/protection-verification-end.json` (`venv`).

### 16.2 Constraint matrix — mcp 1.30.0

| Dependency | mcp constraint | Formal installed | Verdict |
|---|---|---|---|
| anyio | `>=4.5` | 4.16.0 | satisfied |
| httpx-sse | `>=0.4` | not installed | missing_dependency |
| httpx | `<1.0.0,>=0.27.1` | None | missing_dependency |
| jsonschema | `>=4.20.0` | not installed | missing_dependency |
| pydantic-settings | `>=2.5.2` | not installed | missing_dependency |
| pydantic | `<3.0.0,>=2.11.0 (py<3.14)` | 2.14.4 | satisfied |
| pyjwt[crypto] | `>=2.10.1` | not installed | missing_dependency |
| python-multipart | `>=0.0.9` | 0.0.37 | satisfied |
| sse-starlette | `>=1.6.1` | not installed | missing_dependency |
| starlette | `>=0.27 (py<3.14)` | 1.11.2 | satisfied |
| typing-extensions | `>=4.9.0` | 4.16.0 | satisfied |
| typing-inspection | `>=0.4.1` | 0.4.5 | satisfied |
| uvicorn | `>=0.31.1` | 0.58.0 | satisfied |
| websockets | `>=15.0.1 (extra ws)` | 17.4 | satisfied_optional_extra |

### 16.3 Constraint matrix — fastmcp 2.14.7 (evaluated, not adopted)

| Dependency | fastmcp constraint | Formal installed | Verdict |
|---|---|---|---|
| mcp | `<2.0,>=1.24.0` | None | missing_dependency |
| httpx | `>=0.28.1` | None | missing_dependency |
| pydantic[email] | `>=2.11.7` | 2.14.4 | satisfied_email_validator_missing |
| uvicorn | `>=0.35` | 0.58.0 | satisfied |
| websockets | `>=15.0.1` | 17.4 | satisfied |
| authlib | `>=1.6.5` | not installed | missing_dependency |
| cyclopts | `>=4.0.0` | not installed | missing_dependency |
| fakeredis[lua] | `<2.35.0` | not installed | missing_dependency |
| jsonref | `>=1.1.0` | not installed | missing_dependency |
| jsonschema-path | `>=0.3.4` | not installed | missing_dependency |
| openapi-pydantic | `>=0.5.1` | not installed | missing_dependency |
| pydocket | `>=0.17.2` | not installed | missing_dependency |
| rich | `>=13.9.4` | not installed | missing_dependency |

### 16.4 Version conflicts and API-behavior risks

- **Satisfied shared stack constraints**: anyio 4.16.0, pydantic 2.14.4, python-multipart 0.0.37, starlette 1.11.2, typing-extensions 4.16.0, typing-inspection 0.4.5, uvicorn 0.58.0, websockets 17.4, idna 3.22.
- **Missing transitive dependencies to introduce with the candidate**: httpx, httpx-sse, jsonschema, pydantic-settings, pyjwt[crypto], sse-starlette (mcp chain); certifi, httpcore (httpx chain); the fastmcp-only list in 16.3 remains outside the adopted scheme.
- **Runtime behavior risk that version numbers alone cannot settle**: sse-starlette 4.0.1 (mcp transitive) constrains `starlette>=0.49.1` and `anyio>=4.7.0`; formal starlette 1.11.2 and anyio 4.16.0 fall in range by PEP 440, but ASGI/SSE runtime behavior and anyio interaction must be measured in an isolated venv, not judged from version numbers.
- starlette 1.11.2 carries an `extra full` constraint `httpx<0.29.0,>=0.27.0`; that extra is not enabled and does not constitute a runtime constraint; resolved httpx 0.29.0 sits outside that extra's range but the extra is inactive in this scheme.

### 16.5 Formal source-code API usage (read-only grep)

- Under `apps/`, third-party imports observed are `fastapi` and `pydantic`; no `import mcp` / `from mcp` / `import fastmcp` / `from fastmcp` / `import httpx` / `from httpx` was found. The token `mcp` appears only as a feature-flag string in `apps/ai-center/app/config.py` (`mcp_tools`, `mcp_tool`), not as an import.
- No direct `import starlette` or `import uvicorn`; uvicorn is started by `runtime/pc_service.py` as a `python -m uvicorn` subprocess.
- `apps/agent` and `apps/mcp` directories are empty; `apps/api` is an early front-end test service (pid file exists, process exited).

Conclusion: formal code currently has no coupling to mcp/fastmcp/httpx; introducing the new dependency does not change an existing import surface, but the runtime framework stack (starlette/anyio/sse) still requires isolation verification. Evidence: `reports/formal-compatibility-analysis.md` §4.

### 16.6 Dedicated AI Center venv — required, must be isolated

Reasons recorded in `reports/formal-compatibility-analysis.md` §5:

1. Large transitive dependency surface coupled to the shared stack; a transitive upgrade or behavior change would affect the other two FastAPI services sharing the formal venv.
2. Framework-stack cross constraints (sse-starlette on starlette/anyio; future mcp/fastmcp upgrades may require newer starlette/anyio/pydantic); a shared venv cannot pin these versions per ai-center.
3. Formal baseline requires the shared venv to remain unchanged; this read-only recheck confirms 21 packages match the baseline; new dependencies may only enter a dedicated venv.
4. The process model already supports an independent interpreter: `pc_service.py` `Service.argv` uses `VENV_PYTHON`; ai-center can point at a dedicated venv's python while website/file-service keep the shared venv.

**Recommendation**: install mcp (and any future fastmcp/httpx chain) into an ai-center dedicated venv; do not install into `/home/user/personal-cloud/runtime/python-venv`. Isolated-experiment results from `/tmp/p4c-stage1b/venv` must not be used as evidence that the formal environment passes compatibility. Evidence: `reports/agent-c-summary.json` (`decision`), `reports/formal-compatibility-analysis.md` §5.1, §6.

## 17. Formal Project Protection Verification (Start and End)

Read-only access only: `ls`, `cat`, `sha256sum`, read-only sqlite, `ps`, `ss`; no file, venv, database or service under `/home/user/personal-cloud` was modified. Baseline process/port facts recorded without sending any signal.

### 17.1 File SHA-256 baseline comparison

| Baseline | Total | Matched | Changed | Missing | Evidence |
|---|---:|---:|---:|---:|---|
| 72-file list (start) | 72 | 72 | 0 | 0 | `reports/file-hash-verification.json` (`baseline72`); `reports/protection-verification-start.md` §1.1 |
| 94-file list (start) | 94 | 94 | 0 | 0 | `reports/file-hash-verification.json` (`baseline94`) |
| Union dedup (start) | 95 | 95 | 0 | 0 | `reports/file-hash-verification.json` (`union_dedup`) |
| 72-file list (end) | 72 | 72 | 0 | 0 | `reports/protection-verification-end.json` (`baseline_72`) |
| 94-file list (end) | 94 | 94 | 0 | 0 | `reports/protection-verification-end.json` (`baseline_94`) |

The two lists overlap in 71 files; each list's own count was retained and not overwritten. Changed/missing path lists are empty for both lists and the union at both start and end.

### 17.2 Database read-only verification

| File | Size (current) | Mode | Size matches snapshot | Table row counts |
|---|---:|---|---|---|
| `data/sqlite/ai_center.db` | 159744 | `-rw-------` | True | schema_version=1; providers=0; models=0; agents=0; agent_permissions=0; agent_runs=0; run_steps=0; audit_logs=0 |
| `data/sqlite/ai_center.db-shm` | 32768 | `-rw-------` | True | shm/wal, not the main database |
| `data/sqlite/ai_center.db-wal` | 0 | `-rw-------` | True | shm/wal, not the main database |
| `data/sqlite/file_service.db` | 32768 | `-rw-------` | True | schema_version=1; folders=0; files=0; audit_logs=18; sqlite_sequence=1 |
| `data/sqlite/file_service.db-shm` | 32768 | `-rw-------` | True | shm/wal, not the main database |
| `data/sqlite/file_service.db-wal` | 0 | `-rw-------` | True | shm/wal, not the main database |

End-of-run record (`reports/protection-verification-end.json` `database`): `ai_center.db` mtime `2026-12-24T16:06:23.437129+08:00`, size 159744; `file_service.db` mtime `2026-12-24T14:10:03.050924+08:00`, size 32768. WAL files are 0 bytes and match the snapshot; no checkpoint, PRAGMA write or migration was executed.

> **shm note**: the two `-shm` files' mtime is rebuilt by the kernel when a read-only sqlite connection is opened; size (32768) and mode match the baseline. shm is a kernel shared-memory management file and does not indicate the database was written to; both WAL files remain 0 bytes and main-database mtime/size remain at baseline.

Database anomalies: none. Evidence: `reports/db-verification.json`, `logs/db-verification.log`, `reports/protection-verification-end.json` (`database`).

### 17.3 Formal venv freeze comparison (read-only `pip freeze`)

| Metric | Baseline | Current (end) | Evidence |
|---|---:|---:|---|
| Package count | 21 | 21 | `reports/venv-verification.json`; `protection-verification-end.json` (`venv`) |
| Removed | — | none | same (`venv.removed: []`) |
| Added | — | none | same (`venv.added: []`) |
| Common packages | 21 | 21 | same |
| pip freeze return code | — | 0 | `protection-verification-end.json` (`venv.pip_freeze_rc`) |
| site-packages top-level entries | 47 | 47 | `reports/venv-verification.json` |
| dist-info / egg-info entries | 22 | 22 | same |

Key package versions matched baseline at end: fastapi 0.168.4, starlette 1.11.2, uvicorn 0.58.0, python-multipart 0.0.37, websockets 17.4, anyio 4.16.0, pydantic 2.14.4, pydantic_core 2.50.5; httpx, mcp, fastmcp remained not installed. The formal venv `pyvenv.cfg`:

```
home = /opt/python3.12/bin
include-system-site-packages = false
version = 3.12.11
executable = /opt/python3.12/bin/python3.12
command = /opt/python3.12/bin/python3 -m venv /home/user/personal-cloud/runtime/python-venv
```

### 17.4 Secret metadata verification (plaintext never recorded)

| File | Size | Mode | SHA-256 match baseline | Current hash (recorded only; content not printed) |
|---|---:|---|---|---|
| `api_token.txt` | 44 | 0o600 | True | `2193108ddfcdab4edc0f55022932c1220aee40653f7d5570cca271f2483fd94b` |
| `file_service_token.txt` | 44 | 0o600 | True | `b0bf62669220ab50e85853781a1bd4c1c605520d7af455ebdc1270cb7a3fa63f` |
| `ai_center_token.txt` | 44 | 0o600 | None (no historical baseline) | `c61f508673cb263285271e38e45bac9e3b9ac482fdfe33611a3a6e781b339d42` |

The third secret `ai_center_token.txt` has no historical baseline; only current hash/size/mode were recorded and its plaintext was never read into any report. Secret anomalies: none. Evidence: `reports/secrets-verification.json`, `logs/secrets-verification.log`.

### 17.5 Process and ports (facts recorded, no signal operation)

- Baseline process count: 40; current process count: 46. The difference consists of platform/environment processes and the stage's own pip/curl/test runners; no formal service process disappeared relative to the baseline keyword set.
- Formal services registered in `pc_service.py`: website 18083, file-service 18084, ai-center 18085, each started by the shared formal venv's `python -m uvicorn`. The corresponding baseline PIDs (1093/1272/1103) had exited; 18083/18084/18085 are not listening. The baseline `formal-processes.txt` likewise contains no these uvicorn processes, so this matches the baseline stopped state and is **not** judged a process anomaly.
- Listening ports observed (excerpt): 127.0.0.1:8079, 8081, 8091 (python-server), 18081 (gost), 8118 (gost), 6080, 5900 (Xvnc), 9222 (chrome), 10000 (mcp_vm_server), 8080 (caddy), 10900/10901; all are platform/environment processes, not Personal Cloud formal business services.

Process anomalies: none; `anomalies: []` at both start and end. Evidence: `reports/process-ports-verification.json`, `logs/process-ports-verification.log`, `reports/protection-verification-start.md` §5, `reports/protection-verification-end.json` (`anomalies`).

## 18. Unverified Items

The following were not exercised, measured or certified in this stage; each remains **Unverified** and must not be read as a pass.

1. **Real third-party MCP server interoperability** — Only local fictional client/server implementations were started; no real provider or third-party MCP server was contacted. Local loopback success does not imply real-world interop.
2. **HTTP/2** — The Streamable HTTP harness used loopback plain HTTP via httpx/uvicorn; HTTP/2 behavior was not tested.
3. **Proxy traversal** — Proxy variables were deliberately unset; behavior behind an HTTP/SOCKS proxy was not tested.
4. **Public-network deployment** — All HTTP bound 127.0.0.1 on ephemeral ports; no public address, TLS termination, reverse proxy or firewall path was exercised.
5. **Standalone fastmcp package runtime test** — fastmcp 2.14.7 was evaluated from PyPI metadata and a separate download-only eval directory; it was not installed and its runtime behavior was not executed. The bundled SDK `mcp.server.fastmcp` was used in tests instead.
6. **Conformance to the 2026-07-28 specification revision** — SDK 1.30.0 implements an earlier revision; conformance to the newer revision (statelessness, per-request `_meta`, removal of handshake and protocol session) was out of scope and not certified.
7. **Formal-environment smoke test** — No candidate package was installed in the formal venv; no mcp/FastMCP/stdio/streamable-http service import or signature smoke test ran against formal code.
8. **`websockets` / WebSocket transport** — The mcp `ws` extra and the `websockets` package are not installed in the offline venv; this scope exclusion is recorded as UNVERIFIED/NOT APPLICABLE, not as a design failure; no package was installed to compensate.
9. **Vulnerability / malware audit and upstream provenance attestation** — No CVE scan, SBOM VCS cross-check, signature verification or reproducible-build comparison was performed; hash equality with PyPI metadata only.
10. **sse-starlette / starlette / anyio ASGI-SSE runtime behavior in a production-like stack** — Version ranges are satisfied; runtime behavior (stream lifecycle, disconnect handling, anyio task interaction) remains to be measured in the dedicated AI Center venv.
11. **fastmcp optional extras (anthropic/openai)** — Not included in this constraint evaluation.
12. **ai_center_token.txt baseline comparison** — No historical baseline exists; current hash/size/mode recorded only; match status null.

## 19. Risk Register

Risk levels: **High** = blocks formal adoption until addressed; **Medium** = requires dedicated-venv measurement before go-live; **Low** = record and monitor during operation.

| # | Risk | Level | Evidence / basis | Mitigation indicated |
|---:|---|---|---|---|
| 1 | Supply-chain trust gap | High | Artifacts matched PyPI published digests, but no malware scan, CVE audit, attestation or VCS provenance check was performed (Section 5 caveat; Section 18). | Before formal adoption: dependency review, vulnerability scan (e.g. pip-audit/lockfile audit), pinned hash review, and a dedicated venv so a compromised transitive package cannot reach website/file-service. |
| 2 | Hash equality does not imply dependency security | High | SHA-256 match confirms the file equals the PyPI release digest; a compromised upstream release can publish a matching digest (Section 1 disclaimer, Section 5). | Track upstream security advisories for the 29 components; lock versions and review upgrades deliberately; keep the SBOM (`sbom/sbom.json`) under change control. |
| 3 | Specification generation gap (SDK vs 2026-07-28) | High | SDK 1.30.0 still performs the initialize handshake and issues a protocol session id; the newer revision is stateless with no protocol session (Section 10.1). | When upgrading the SDK, re-run the compliance matrix against the target revision; do not market SDK behavior as new-spec compliant in the interim; record the supported protocol version explicitly. |
| 4 | Framework-stack cross constraints | Medium | sse-starlette constrains starlette/anyio; future mcp/fastmcp upgrades may raise starlette/anyio/pydantic floors; the formal shared venv already runs FastAPI/starlette/uvicorn (Section 16.4). | Pin and measure the shared stack inside the dedicated AI Center venv; keep formal shared venv packages unchanged; record version diffs between the two venvs. |
| 5 | SSE / ASGI runtime behavior unverified | Medium | Version numbers fall in range, but stream lifecycle, disconnect and anyio interaction between sse-starlette 4.0.1, starlette 1.11.2 and anyio 4.16.0 was not exercised in a production-like service (Section 16.4, Section 18). | Run ASGI/SSE smoke and concurrency tests in the dedicated venv before exposing the MCP HTTP endpoint. |
| 6 | Isolated-venv operational burden | Medium | The candidate stack must live in a dedicated venv with its own lock, hash verification and offline wheelhouse; runtime must point `VENV_PYTHON` at it (Section 16.6). | Document venv creation, lockfile regeneration and offline install procedure; retain wheelhouse and hash manifest for rebuilds; add periodic re-verification. |
| 7 | DB read-only open refreshes shm mtime | Low | The -shm mtime is rebuilt by the kernel on a read-only sqlite connection; size/mode and WAL bytes remain baseline; no write occurred (Section 17.2 note). | Record this behavior in future protection verification procedures; compare size, mode, WAL bytes and main-database mtime rather than shm mtime alone. |
| 8 | Protocol error-code SDK deviation | Low | Unknown methods surface as -32602 (INVALID_PARAMS) rather than spec-standard -32601 (METHOD_NOT_FOUND); recorded as-is without normalization (Section 13 findings). | Document the observed SDK code mapping in the client integration layer; revisit on SDK upgrade. |
| 9 | Transport-only evidence scope | Low | 39 pass cases cover local stdio and loopback HTTP edge paths only; they do not cover third-party interop, proxy, public network or HTTP/2 (Section 18). | Add integration and deployment-stage test layers after the dedicated venv baseline is established. |

## 20. Final Go / No-Go

### 20.1 Scope-separated verdict

| Scope | Verdict | Boundary of the conclusion |
|---|---|---|
| Controlled dependency acquisition from official PyPI; SHA-256 verification; offline `--require-hashes` install into the isolated venv; isolated stdio and Streamable HTTP transport smoke/edge tests; formal project protection baseline preservation | **GO** | Applies only to the isolated offline environment `/tmp/p4c-stage1b` as defined for Task P4-C Stage 1B. The 29 wheels, lock, SBOM, license inventory and local spec copies produced here are the stage deliverables. |
| Installing mcp/fastmcp/httpx into the formal shared venv; running an MCP service against formal code; formal deployment or exposure to a real third-party MCP ecosystem | **No-Go** | Requires an independent dedicated AI Center venv, runtime behavior verification against the formal framework stack, formal-environment smoke tests, and the preconditions in 20.2. Isolated-experiment results are not formal compatibility evidence. |

### 20.2 Preconditions before formal adoption

1. Create a dedicated AI Center venv (separate from `/home/user/personal-cloud/runtime/python-venv`); install the locked mcp stack there only; keep the formal shared venv's 21 packages unchanged.
2. Verify ASGI/SSE runtime behavior of sse-starlette 4.0.1 + starlette 1.11.2 + anyio 4.16.0 + uvicorn 0.58.0 in that dedicated venv with a minimal service smoke test and concurrency/disconnect checks.
3. Run formal-source import and startup smoke test for the ai-center service pointing `VENV_PYTHON` at the dedicated venv; confirm website and file-service continue using the shared venv.
4. Perform a dependency vulnerability/provenance review of the 29 locked components; retain SBOM, hash manifest and wheelhouse for offline rebuild and audit.
5. Record the supported MCP protocol revision explicitly; track SDK upgrades against the 2026-07-28 specification revision and re-run the compliance matrix when the SDK or spec changes.
6. If a WebSocket transport is later required, evaluate and install the mcp `ws` extra (and `websockets`) in the dedicated venv; the current scheme excludes it by design.

### 20.3 Items not authorized in this stage (no action taken)

1. No package install, upgrade, uninstall or lockfile mutation in the formal shared venv.
2. No modification, migration, checkpoint or write to any formal database file.
3. No change to formal source code, configuration, service process, port or secret.
4. No download or installation of standalone fastmcp into a runtime environment; evaluation remained download-only and metadata-based.
5. No connection to a real third-party MCP server, public endpoint, business API or external authentication provider.
6. No claim of conformance to the 2026-07-28 specification revision, and no formal-environment compatibility certification.

### 20.4 Deliverable index (absolute paths)

- `/tmp/p4c-stage1b/reports/P4-C-stage1b-controlled-dependency-protocol-acceptance.md` (this report, Markdown)
- `/tmp/p4c-stage1b/reports/P4-C-stage1b-controlled-dependency-protocol-acceptance.txt` (plain-text equivalent)
- `/tmp/p4c-stage1b/reports/dependency-pipeline-report.md`, `reports/agent-a-summary.json`
- `/tmp/p4c-stage1b/reports/spec-acquisition-report.md`, `spec/spec-manifest.json`, `spec/spec-compliance-matrix.md`
- `/tmp/p4c-stage1b/reports/formal-compatibility-analysis.md`, `reports/agent-c-summary.json`
- `/tmp/p4c-stage1b/reports/transport-test-report.md`, `reports/agent-d-summary.json`, `tests/results/`, `tests/transcripts/`
- `/tmp/p4c-stage1b/reports/protection-verification-start.json`, `reports/protection-verification-start.md`, `reports/protection-verification-end.json`
- `/tmp/p4c-stage1b/requirements/`, `sbom/`, `licenses/`, `wheelhouse/`, `downloads/`, `logs/`

---

*Report generated for task `P4-C-STAGE1B-CONTROLLED-DEPENDENCY-ACQUISITION`. All quoted numbers, hashes, versions and verdicts trace to the evidence files listed above; items lacking evidence are marked Unverified.*
