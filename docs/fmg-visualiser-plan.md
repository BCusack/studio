# FMG visualiser — plan

An interactive, embedded visualisation of the **Fibonacci Memory Graph** decay rules, shown inside the paper page
`/Research/Fibonacci Memory Graph Architecture`. A spatial node graph where memories strengthen, decay and get
pruned as you press play and adjust the parameters.

**Source of truth for the maths:** BCusack/Seon `Research/Fibonacci Memory Graph Architecture.md` §3.3–3.5
(corrected in Seon PR #19), and the Python reference implementation in the FMG-Memory-Bench repo
(`src/fmgbench/memory/decay.py`). The visualiser must behave exactly like that code.

## 1. Embed mechanism

```
Seon markdown  ──marked──▶ HTML ──sanitize──▶ split on embed markers ──▶ <article>
                                                     │
                                  text chunks (SSR)  +  <Embed id="fmg-visualiser"/> (client)
```

1. **Marker in the paper** (Seon repo, placed after §3.4):
   ```html
   <div class="seon-embed" id="fmg-visualiser"></div>
   ```
   `div` with `class`/`id` already passes the sanitiser — no allowlist change.
2. **Split in `src/app/[...slug]/page.tsx`**, after `sanitizeHtml(...)`:
   - Regex: `/<div class="seon-embed" id="([a-z0-9-]+)"><\/div>/g`
   - Produce `[html, embedId, html, embedId, html …]`. Render each html chunk as
     `<div className="contents" dangerouslySetInnerHTML=…/>` inside the same `<article>`, and each embed id
     through the registry. Unknown ids render nothing (and log once in dev).
   - Pages with no marker must render byte-for-byte as before.
3. **Registry** `src/components/embeds/index.tsx`: `{ "fmg-visualiser": dynamic(() => import("./fmg-visualiser"), { ssr: false, loading: Fallback }) }`.
   An allowlist — markdown can only pick from registered components.
4. **Fallback / no-JS:** a short static paragraph + static figure describing what the visualiser shows,
   so crawlers and no-JS readers still get the content. Not a skeleton that hides text.

## 2. Engine — `src/components/embeds/fmg-visualiser/engine.ts`

Pure TypeScript, no React, deterministic (seeded RNG). Port of `decay.py`:

| Rule | Behaviour |
|---|---|
| Fibonacci | `F_1 = F_2 = 1` |
| New node | `S = sInit`, `r = 1`, `checkpoint = t + tau·F_1` |
| Reinforce (mention or click) | `r += 1`, `S = min(S + delta / r, 1)`, `checkpoint = t + tau·F_r` |
| Checkpoint missed | `S /= φ`; then `r = max(r−1, 1)` (**regress**, paper default) or `r += 1` (**advance**, §3.4.1); `checkpoint += tau·F_r` |
| Prune | `S < sMin` → remove node and its edges |
| FMG-T edges | Facts mentioned in the same event are linked; degree ≤ `F_{r+2}`; drop weakest-neighbour edge |

API sketch:
```ts
type Params = { tau: number; sMin: number; sInit: number; delta: number;
                schedule: "regress" | "advance"; degreeCap: boolean };
createSim(params, stream, seed) -> Sim
sim.step(): SimEvent[]          // advance one interaction-event; returns prunes, decays, reinforcements, edge drops
sim.reinforce(id)               // user click
sim.nodes / sim.edges / sim.t / sim.history(id)   // S over time for the chart
pruneTime(r, s0, sMin, tau)     // closed form from the paper
```
Stream generator: port of `data/synthetic.py` profiles (core / occasional / one-off / burst), with presets.

**Tests** (`engine.test.ts`, add `vitest` as a dev dependency + `npm run test`):
- `pruneTime` equals simulated prune time for r = 1..11, sMin ∈ {0.3, 0.05, 0.001}, tau ∈ {1, 2}
- one missed checkpoint multiplies S by exactly 1/φ
- advance schedule prunes later than regress
- degree cap never exceeded
- same seed → identical run

## 3. UI

**Node graph** (`graph-canvas.tsx`, `d3-force` on `<canvas>`, ~60 fps, up to ~300 nodes):
- radius and opacity ∝ salience S
- colour = stage r (cool → warm), from theme CSS variables so light/dark both work
- thin arc around each node = progress to next checkpoint
- edges = FMG-T links; a dropped edge flashes briefly
- prune = shrink + fade out; S_min shown in the legend
- hover → tooltip (fact text, S, r, events to next checkpoint); click → reinforce

**Controls** (`controls.tsx`, existing Radix `Slider` / `Switch` / `Button` from `src/components/ui`):
- play / pause / step / reset, speed (events per second)
- τ, S_min, δ, S_init sliders; schedule toggle (regress / advance); degree-cap toggle
- stream preset + seed
- live stats: nodes, pruned, edges, current event t

**Salience chart** (`salience-chart.tsx`, recharts — already installed): S(t) for the selected node, Fibonacci
checkpoints as vertical markers, S_min as a dashed line.

**Compare mode:** two graphs side by side (regress vs advance) on the same seeded stream — the trade-off in §3.4.1.

**Layout:** full article width; stacks vertically on mobile; respects `prefers-reduced-motion` (no autoplay).

## 4. Phases

| Phase | Deliverable | Done when |
|---|---|---|
| 1 | `engine.ts` + tests + stream generator | `npm run test` green, numbers match the Python benchmark for the same rules |
| 2 | Embed mechanism + registry + fallback (placeholder component) | Marker renders the placeholder on the paper page; other pages unchanged; text still in `curl` output |
| 3 | Graph canvas + controls | Play/pause/step works, sliders change behaviour live, click reinforces |
| 4 | Salience chart + compare mode + presets | Regress vs advance visible side by side |
| 5 | Polish | Dark mode, mobile, reduced motion, typecheck/lint/build clean |
| 6 | Seon PR adding the marker to the paper | Live on theseonproject.com |

## 5. Acceptance checks
- `curl -s <paper url> | grep "Fibonacci Memory Graph"` still shows the full paper text (crawler readability).
- `npm run typecheck && npm run lint && npm run build && npm run test` all pass.
- No new CSP origins needed (d3-force is bundled, not CDN).
- Bundle: visualiser code only loads on pages with the marker (dynamic import).

## Open questions
- Should clicks also count as retrieval for the edge graph, or only reinforce salience?
- Default τ for the demo: τ = 1 forgets very fast at per-event speed; the benchmark suggests τ ≈ 5–10 reads better visually.
