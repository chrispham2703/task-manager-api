# AI Workflow — Failure Log

## Entry 1 — README claimed "production-grade" CI; it was actually red

**What happened:** The README badge and the "CI/CD Pipeline" section describe a
working Newman-based API test job. The actual `main` branch's `api-tests` job had been
failing for months — nobody had checked the badge against reality.

**Root cause:** `postman/Task-Manager-API.postman_environment.json`'s `baseUrl` was
`http://app:8080` — the Docker Compose *internal* network hostname, which only
resolves for a request issued from inside that network. Newman in CI runs on the bare
GitHub Actions runner (`npm install -g newman` on the host, not `docker compose exec`),
where the app is only reachable at `http://localhost:8080` — exactly what the workflow's
own health-check step, one step earlier, already curled successfully.

**How I caught it:** Asked Claude to investigate before changing anything, rather than
assuming the README's claims were accurate. It read `ci.yml` alongside the environment
file and spotted the hostname mismatch by comparing it against the health-check step
sitting right next to it in the same job.

**What I changed:** `baseUrl` → `http://localhost:8080`. Verified with a full local run
(`docker compose up -d --build` + `newman run ...`) before pushing — 33/33 requests,
57/57 assertions passed.

## Entry 2 — The first proposed fix would have swapped one CI failure for another

**What happened:** There was a second, near-duplicate environment file
(`Task-Manager-API-Docker.postman_environment.json`) with the same `baseUrl` bug, but
using templated emails (`usera-{{$timestamp}}@example.com`) instead of static ones —
presumably meant to make reruns safer without a full DB wipe. Consolidating to that
version (fix `baseUrl`, keep the templating) looked like the more "complete" fix.

**How I caught it:** Ran it locally instead of reasoning about it and pushing. The
templated version failed differently: 20 of 33 requests failed, starting with
`expected 'usera-1789335111@example.com' to deeply equal 'usera-{{$timestamp}}@example.com'`.

**Root cause:** The collection's test scripts assert against
`pm.environment.get('emailA')` directly. Postman only resolves `{{$timestamp}}`-style
dynamic variables when substituting them *into a request* (URL/body/header) — a script
calling `.get()` on the same variable gets back the raw, unresolved string. The
templated-email idea had apparently never been run end-to-end; nothing in CI ever
exercised that file.

**What I changed:** Reverted to static emails in the one environment file that's kept.
This is safe because CI's "Stop stack" step already runs `docker compose down -v`
between runs, wiping the DB — there's no cross-run duplicate-email risk to solve here.
Deleted the redundant `-Docker` file rather than fixing a second copy of the same bug.
Lesson encoded in `CLAUDE.md`'s landmines list so a future session doesn't reintroduce
the templating without also fixing the test scripts.

## Entry 3 — A previous CI "fix" treated the symptom, not the cause

**What happened:** After the `baseUrl` fix, the pipeline still showed red overall — a
separate job, `dependency-check` (OWASP CVE scan), was failing. Its real error:
`NvdApiException: Invalid API Key, length of 0` — OWASP's tool now requires a (free)
NVD API key to download current CVE data; without one, the update fails outright
rather than degrading gracefully.

**The evidence of a prior attempt:** An earlier commit is literally titled "Fix CI:
make OWASP dep-check non-blocking" — but its only change was raising
`-DfailBuildOnCVSS` from 9 to 11 (i.e. "don't fail the build on a CVSS-9+ finding").
That flag only governs what happens *after* a successful scan finds a vulnerability —
it does nothing for a scan that fails before it can even run, which is what was
actually happening. The commit's title described the intended outcome, not what the
diff actually did; nobody had read the actual error message when writing that fix.

**What I changed:** Added `continue-on-error: true` to the job (the fix the earlier
commit's title claimed to make), plus optionally forwarding an `NVD_API_KEY` repo
secret via `-Dnvd.api.key=...` if one is ever added — so the scan is a no-op today but
becomes a real, working CVE check the moment a free NVD key is registered and added as
a secret, with no further workflow changes needed.
