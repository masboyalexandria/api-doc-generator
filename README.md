# No API Docs? Generate Them From Your Real Routes

![logo](logo.png)

Your API has no docs because writing them by hand loses to shipping. This skill scans your real Next.js and Express routes, extracts every endpoint, param, body field, and status code with file:line proof, scores completeness /100, and writes API.md — never inventing a field.

**[Get the full skill on Agensi — $9.99](https://www.agensi.io/r/MASBOY?to=/skills/no-api-docs-generate-them-from-your-real-routes)** · This repository is a **showcase**: real output from a real run. The full skill (scanner script + instructions) is on Agensi; no paid source is in this repo.

## Real proof (PredArena, re-run 11 Dec 2026)

```
$ node scripts/api-docs.mjs solana-perps/app --out api-docs-out
api-doc-generator: 5 endpoints, completeness 92/100
  methods: GET×4 POST×1
  inputs: 8 query, 1 path, 0 header, 1 body
  statuses: 200, 400, 404, 502; error responses: 11; TODOs: 8 (+5 description)
```

- **Endpoints:** `GET /api/balances`, `POST /api/faucet`, `GET /api/market/{pda}`, `GET /api/markets`, `GET /api/portfolio`
- **Completeness 92/100** — status 5/5, error 5/5, inputs 5/5, success shape 3/5 (formula `30×status + 25×error + 25×inputs + 20×shape`)
- `GET /api/markets` documents all five query params exactly as written — `featured` (optional flag, compared to `"1"`), `tab: MarketTab` (default `live`), `sort: MarketSort` (default `activity`), `q` (default `""`), `limit: number` (default `60`, clamped 1–200) — each with its `app/api/markets/route.ts` line number, both 502 `{error}` messages verbatim, and a curl example.
- `POST /api/faucet` shows the `wallet` body field, both 400 messages verbatim ("invalid body", "invalid wallet"), and the full 200 shape.
- Where a response is built inside a helper, the docs name it as a TODO instead of guessing: "Response shape for 200 is built by `getBalances()` — document its return type."
- Deterministic: two consecutive runs produce byte-identical `API.md` and `api.json`. Express path verified on a labeled synthetic fixture (5 endpoints, 90/100).

## Sample output (full, unedited)

- [`sample-output/API.md`](sample-output/API.md) — the complete generated reference for PredArena
- [`sample-output/api.json`](sample-output/api.json) — the machine-readable evidence behind it

## Pair it with

README Lite documents the repo, API Doc Generator documents the API, and Release Pack Pro ships it — one code-to-documented-to-shipped pass, each doing the part the others don't. See the full catalog: [agent-skills-by-masboy](https://github.com/masboyalexandria/agent-skills-by-masboy).

---

Disclosure: links to Agensi on this page are affiliate links — if you sign up through them, Mas Boy may earn a commission at no extra cost to you.
