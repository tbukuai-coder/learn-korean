# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this is

A static Korean **beginner course app** (`index.html`) — structured lessons (hangul, phrases, numbers, grammar), not flashcards. All content in `data/` as JSON, fetched at startup. Zero dependencies, no build step. It IS its own git repo, pushed to github.com/tbukuai-coder/learn-korean and served via GitHub Pages (main branch root): https://tbukuai-coder.github.io/learn-korean/ Same visual family as `../korean-flashcards/`, `../japanese-flashcards/`, `../english-flashcards/`, but a different engine: a step player (note/table/quiz), so fixes do NOT port 1:1 between them.

Because data loads via `fetch()`, the app only works over HTTP — never test by opening `index.html` from disk; run `python3 -m http.server` in this directory instead.

## Content model

`data/lessons.json` — ordered unit manifest; each unit: `{id, emoji, name, en, desc, color, lessons:[{id, title, file}]}`. Lesson order across units (flattened) defines the "下一课" chain.

`data/<lessonId>.json` — `{title, steps:[...]}`. Step types, all rendered one-per-screen:

- `{"t":"note","title","text"}` — explanation. `text` uses `\n` for paragraph breaks and may contain `<b>` tags (it is injected as HTML — author content only, never user input).
- `{"t":"table","title","rows":[{ko,rr,zh}]}` — tap a row to TTS-speak `ko` (ko-KR). `rr` is Revised Romanization.
- `{"t":"quiz","q","opts","a","why"}` — four options, `a` = correct index (options shuffled at render), `why` shown after answering.

Rules:
- **Lesson `id` is the localStorage progress key** (`learn-korean-v1`) — renaming an id resets that lesson's stars. Keep ids stable.
- `opts` must have exactly 4 entries; `a` in 0–3. Keep every lesson to ≥3 quiz steps so star scoring (3⭐ = all right, 2⭐ = one miss, 1⭐ = ≥half) stays meaningful.
- Korean content must be accurate — 收音/连音 explanations, 助词 collocations, and 아/어요 conjugations were checked; keep that bar for new lessons.

## Verifying changes

No test suite. Before committing data changes:

```bash
python3 - <<'EOF'
import json
man = json.load(open('data/lessons.json'))
ids = []
for u in man:
    for l in u['lessons']:
        ids.append(l['id'])
        d = json.load(open('data/' + l['file']))
        assert d.get('title') and d.get('steps'), l['id']
        nq = 0
        for s in d['steps']:
            assert s['t'] in ('note','table','quiz'), s
            if s['t']=='note': assert s.get('title') and s.get('text')
            if s['t']=='table': assert s.get('title') and all(r.get('ko') and r.get('rr') and r.get('zh') for r in s['rows'])
            if s['t']=='quiz':
                nq += 1
                assert len(s['opts'])==4 and 0<=s['a']<4 and s.get('why'), s
        print(l['id'], len(d['steps']), 'steps,', nq, 'quiz OK')
assert len(ids)==len(set(ids)), 'duplicate lesson ids'
EOF
```

If `index.html` changed, also `node --check` the extracted `<script>` block, then smoke-test over `python3 -m http.server`. After pushing, GitHub Pages redeploys in ~1 minute; confirm with `curl -s https://tbukuai-coder.github.io/learn-korean/data/lessons.json`.

## Conventions

- UI text is Chinese-first; keep new UI strings consistent.
- Commit as `tbukuai-coder <tbukuai@gmail.com>` (already set repo-locally).
- TTS uses `ko-KR`; don't assume a Korean voice exists — the app must stay fully usable silent.
- Update `README.md` alongside any change to the content model or unit list.
