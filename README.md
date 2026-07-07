# 韩语学堂 · Learn Korean

A zero-dependency HTML **structured beginner course** for Korean — one `index.html` plus lesson JSONs in `data/`. Where its sibling `korean-flashcards` drills vocabulary, this app teaches: you step through explanations, tap-to-listen tables, and inline quizzes, lesson by lesson. UI is Chinese-first for Chinese-speaking learners.

## The course (4 units · 13 lessons)

- 🔤 **第一单元 · 韩文字母 (한글)** — basic vowels, basic consonants, tense consonants & compound vowels, final consonants (받침) with the 7 representative sounds and liaison
- 💬 **第二单元 · 常用短语 (표현)** — greetings & farewells (the two "goodbyes"), politeness, self-introduction template, survival phrases (주세요 pattern)
- 🔢 **第三单元 · 数字 (숫자)** — Sino-Korean numbers (dates/money/phone), native Korean numbers with counters (개/명/살/시, 하나→한 contraction)
- 🧩 **第四单元 · 基础语法 (문법)** — 은/는 + 이에요/예요/입니다 "to be" sentences, particles 이/가·을/를·에/에서, present-tense 아/어요 conjugation with 안 negation

## Run it

Serve the folder over HTTP and open it in any modern browser — no build step, no dependencies. Live at https://tbukuai-coder.github.io/learn-korean/ (GitHub Pages). Locally:

```bash
cd learn-korean
python3 -m http.server 8000   # then open http://localhost:8000
```

A server is needed because lessons load from `data/*.json` via `fetch()`, which browsers block on `file://` — double-clicking `index.html` shows a friendly error explaining this. Mobile-friendly; light/dark theme follows the system.

## How a lesson works

Each lesson is a sequence of steps, one per screen, with a progress bar:

- **📌 讲解 (note)** — a short explanation card (Chinese, with key Korean bolded)
- **🗣️ 发音表 (table)** — rows of Korean + Revised Romanization + Chinese; tap any row to hear it via the Web Speech API (`ko-KR` voice; the app stays fully usable if none is installed)
- **✍️ 小测验 (quiz)** — four-choice questions with an explanation shown after answering (A–D keys and Enter work on desktop)

Finishing a lesson scores 0–3 stars from quiz accuracy (all correct = 3⭐, confetti at 2⭐+), records your best stars per lesson, offers the next lesson in one tap, and counts toward the 🔥 daily streak. Progress lives in `localStorage` under `learn-korean-v1`; "清空全部进度" in the footer resets everything.

## Extending the course

All content lives in `data/`:

- `data/lessons.json` — the unit manifest: `{"id", "emoji", "name", "en", "desc", "color", "lessons": [{"id", "title", "file"}]}` in display order.
- `data/<lessonId>.json` — one file per lesson: `{"title", "steps": [...]}` with three step types:

```json
{"t": "note",  "title": "...", "text": "第一段\n第二段，可用 <b>加粗</b>"}
{"t": "table", "title": "...", "rows": [{"ko": "안녕하세요?", "rr": "annyeonghaseyo", "zh": "你好"}]}
{"t": "quiz",  "q": "问题？", "opts": ["对", "错1", "错2", "错3"], "a": 0, "why": "解析"}
```

`a` is the index of the correct option in `opts` (options are shuffled at render time). **To add a lesson**: create its JSON, add a record to the right unit in `lessons.json` — the app renders it automatically. Lesson `id` is the progress key, so renaming an id resets that lesson's stars.
