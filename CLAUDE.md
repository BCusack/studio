# studio — theseonproject.com

Next.js 16 / React 19 site for The Seon Project. Hosted on Firebase App Hosting with Cloudflare in front.

## How content pages work
- Markdown lives in a separate repo, **BCusack/Seon**, fetched at request/build time via `src/lib/github.ts`.
- `src/app/[...slug]/page.tsx` renders it: `marked` (+ KaTeX) → heading anchors → `sanitize-html` allowlist → one `<article className="markdown-content">` via `dangerouslySetInnerHTML`. `revalidate = 3600`.
- The sanitiser strips scripts, data-attributes and unknown tags. Anything interactive must be a React component, not markdown HTML.
- `/llms.txt` and `/llms-full.txt` (`src/app/llms*.txt`, `src/lib/llms.ts`) expose content to AI crawlers.

## Non-negotiables
- **AI-crawler readability matters.** Content must be in the server-rendered HTML. Never wrap pages in a Suspense/loading boundary that hides prerendered content (a root `loading.tsx` once caused this — see PR #30). Interactive embeds load client-side, but the surrounding text stays server-rendered.
- Keep the `sanitize-html` allowlist tight; don't widen it to make an embed work.
- CSP is set in `next.config.ts`; new third-party scripts or origins need a CSP update.

## Commands
```bash
npm install
npm run dev        # http://localhost:9002
npm run typecheck
npm run lint
npm run build
```

## Current work
- **FMG visualiser** (branch `feat/fmg-visualiser`): see `docs/fmg-visualiser-plan.md`.

## Working with Brian
- Before editing files, give a short summary of the planned edit and wait for his OK.
- Prefers full rewritten files over partial snippets.
- Keep answers concise. Likes diagrams.
