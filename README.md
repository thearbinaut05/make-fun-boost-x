# make.fun Boost X — QuantumAdvanced entry

Entry for make.fun bounty `boost-x-daily-20261222-2000`
(https://make.fun/bounty/boost-x-daily-20261222-2000), deadline
2026-12-23 12:00 PST. Prize pool $100, top 50 places.

Paid-promotion disclosure: these posts promote make.fun as part of that
paid bounty. No other affiliation with make.fun.

## Contents
- `main.ts` — Node 22, standard library only. Copies `POSTS.json` from the
  repo root (`/bot`, or `$MAKEFUN_BOT_DIR`) to `/output/POSTS.json`
  (or `$MAKEFUN_OUTPUT_DIR`) and exits 0.
- `POSTS.json` — `{"posts": [...]}` list of up to 4 X post URLs. Currently
  empty: fill with the real quote/reply URLs immediately after posting.
  Do not submit with an empty/placeholder list.
- `LICENSE` — MIT.
- `DRAFT-POSTS.md` — 4 distinct draft posts; insert the play code verbatim
  and tailor each to the specific @makefunai pool post it answers.
- `transcript/` — transcript bundle slot; see `transcript/README.md`.

## Run check
```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/POSTS.json
```

## Before submitting (Ian/parent taps)
1. Public X account confirmed; like each @makefunai pool post answered.
2. Post up to 4 quotes/replies, each to a different pool post, each with
   make.fun/@makefunai and the play code in its own words.
3. Put the 4 post URLs in `POSTS.json`, commit, submit immediately
   (score counts gains after entry baseline).
4. Attach the genuine recorded session transcript bundle — a
   handed-over/exported session takes no paid place per the Dec 22 check.
