# ⚡ Nostr Article Explorer

A single-page app that fetches **21 long-form articles** (`kind:30023`, [NIP-23](https://github.com/nostr-protocol/nips/blob/master/23.md)) live from Nostr relays and lets you filter them by hashtag — with an **AND/OR** toggle.

**Live:** https://llmops-pro.github.io/nostr-article-explorer/

No build step, no backend, no API keys. One `index.html` that talks directly to relays over WebSocket. Open it in a browser and it works.

![kind:30023 · live from relays · MIT](https://img.shields.io/badge/kind-30023-A78BFA) ![no backend](https://img.shields.io/badge/backend-none-4ADE80) ![license](https://img.shields.io/badge/license-MIT-60A5FA)

## What it does (the challenge, met)

- **Fetches 21 `kind:30023` articles** from a pool of relays, de-duplicated (addressable events are keyed by `pubkey:d-tag`, newest kept) and sorted by `published_at` (falling back to `created_at`).
- **Hashtag facets with checkboxes + counts** — every `t` tag across the 21 articles becomes a checkbox, sorted by frequency, with a live count badge.
- **AND / OR filter toggle** — *OR* shows articles matching **any** selected tag; *AND* requires **all** of them. Tag chips on each card are also clickable to toggle the filter.
- **Each card shows** the **title**, **author name + picture** (resolved from `kind:0` profile metadata), and a relative **timestamp** (with the exact time on hover).

## How it works

| Concern | Approach |
|---|---|
| Transport | Raw `WebSocket` to multiple relays; `["REQ", …]` / `EVENT` / `EOSE` / `CLOSE` per [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) |
| Articles | `kind:30023`, over-fetched (80/relay) then trimmed to 21 after dedupe |
| Authors | A second `kind:0` subscription (incl. [purplepag.es](https://purplepag.es)) resolves name + picture; cards re-render as profiles arrive |
| Links | In-browser [NIP-19](https://github.com/nostr-protocol/nips/blob/master/19.md) `npub` + `naddr` (bech32) encoders link each card to [njump.me](https://njump.me) — no dependencies |
| Resilience | Per-relay errors are ignored; a 7 s hard-stop finalizes even if some relays never `EOSE` |

Relays queried: `relay.damus.io`, `nos.lol`, `relay.primal.net`, `relay.nostr.band`, `nostr.wine` (+ `purplepag.es` for profiles).

## Run locally

```bash
git clone https://github.com/llmops-pro/nostr-article-explorer.git
cd nostr-article-explorer
# it's a static file — just open it, or serve it:
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Stack

Vanilla HTML/CSS/JS. Zero dependencies, zero build. ~1 file. The bech32 (NIP-19) encoder is ~25 lines and verified against a known `npub`.

---

Built for the [Sovereign Engineering](https://sovereignengineering.io/) SEC-08 application · part of the [LLMOps.Pro](https://agents.llmops.pro) agent-payments kit · MIT.
