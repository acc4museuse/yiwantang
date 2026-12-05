# 一碗汤 · 海龟汤推理小馆 (Yi Wan Tang — Turtle Soup推理馆）

**Live:** https://soup.bigfishlab.us.ci

A lateral-thinking puzzle game （海龟汤）: the player sees only the surface of a strange story and must ask yes/no questions. An AI host who knows the full truth answers 是 / 否 / 不相关， lights up key clues as the player uncovers them, and judges the final guess against a key-fact checklist.

## Why this product

- Single mechanic, understood in 10 seconds; a round takes 5–15 minutes
- Instant feedback loop: every question gets an immediate verdict, key clues light up, and a win produces a rated, shareable result card
- The AI's job is bounded (judge against a fixed truth + key-fact list), which is far more reliable than open-ended AI scoring
- Payment hooks are designed into the loop from day one: free soups on the menu, locked "汤包" (puzzle packs) visible with an email waitlist; hints are the natural consumable

## Content at launch

4 playable soups (2 classics re-hosted, 2 originals), each with: surface story, full truth, 3–4 key facts, 2 hints. 2 locked teaser soups for the upcoming pack.

## Stack

Single Cloudflare Worker · Workers AI (`@cf/meta/llama-3.3-70b-instruct-fp8-fast`) as host/judge · KV for counters + waitlist · $0/month. AI calls have a 22s timeout; on failure the player is asked to re-ask (no fake verdicts).

## Files

- `index.html` — the full app (menu, game, modals)
- `worker.js` — generated worker (app + soup data + judging API). Source parts: `app_head.html`, `app_body.html`

## Roadmap

1. More soups + themed packs; unlock via 爱发电 (domestic) / Creem (overseas)
2. Daily soup （每日一汤） + streaks for retention
3. Share-card image generation for social spread
4. Player-submitted soups (UGC) with review
