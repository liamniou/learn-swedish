# Agent guide: adding homework to the Svenska portal

This repo is a Swedish learning portal with a Russian UI (flashcards, spaced repetition, quizzes, written book exercises). It runs on the home server eva00 and is deployed through `liamniou/gitops`. The learners are Russian speakers studying with **Rivstart A1+A2** (Textbok and Övningsbok).

These instructions are written for an agent that works **only through GitHub MCP and Google Sheets MCP**: it can read and write files in GitHub repos and read GitHub Actions results, but it has no shell, no access to eva00 and no browser. Steps that need more than that are marked **🖥 host only**. Don't attempt them; tell the user they're pending.

## Hard rules

1. **Every homework message is a new lesson folder**, even on the same day or topic. Never add material to an existing lesson unless the user explicitly asks.
2. **The repo, the Docker image and `liamniou/gitops` are public.** Never commit textbook scans, page images, PDFs, audio files, audio URLs, transcripts, PINs or any credential. Lessons contain only your own text: word lists, exercise text retyped from the book, model answers and notes in your own words.
3. **Never rename** a lesson folder, a word's `sv`, a drill `title`/`id` or an exercise `id`. User progress is keyed by them, so a rename silently resets progress.
4. **Never duplicate a word** that exists in any lesson. CI rejects it, because duplicates split progress.
5. **Every word needs `pron`**, a Cyrillic pronunciation with stress.
6. After pushing, check that CI passed (step 7) before deploying.

## Workflow

### 1. Collect the homework

The user sends some combination of:
- **New words** in the Google Sheet (step 2), sometimes also pasted in the message.
- **A book page**: "textbok s 14", "övningsbok s 10", "övn s 13". If they reference a page without a screenshot or retyped text, **ask for a screenshot**. The book PDFs are not in the repo and must never be added.
- **A worksheet image**, e.g. "Предложения на перевод".
- **A listening track**: "трек 5". See step 5.

### 2. Fetch words from Google Sheets

Sheet: https://docs.google.com/spreadsheets/d/1iDYxsVlxWKDL4AlM3Fa8CVRr6hsKgC95AlgDutlhepc/edit?gid=0#gid=0 (spreadsheet id `1iDYxsVlxWKDL4AlM3Fa8CVRr6hsKgC95AlgDutlhepc`, first sheet, `gid=0`).

- Read the whole first sheet with Google Sheets MCP. Column A is Swedish and column B is Russian. Ignore other columns and any header row.
- The sheet is **cumulative**: it holds every word given so far, not only the new ones. Most rows already exist in the portal.
- Rows can be messy: a verb in its present form (`bor`, `sitter`), a noun without en/ett (`tand`), a phrase (`Vad jobbar du med?`), a trailing `-` (`jätte-`), a missing translation, or a stray letter in an extra column. Normalize them as in step 3.

### 3. Work out which words are new

1. Read `lessons/index.json`, then every `lessons/<id>/lesson.json`, and collect every `sv` (and verb `hint`s).
2. Normalize every sheet word to portal form:
   - **Verbs** go in as `att` + infinitive. Present `bor` → `att bo`, `pratar` → `att prata`, `söker` → `att söka`, `förstår` → `att förstå`, `är` → `att vara`, `gör` → `att göra`. Keep particles: `tittar på` → `att titta på`.
   - **Nouns** go in with `en`/`ett`: `tand` → `en tand`, `efternamn` → `ett efternamn`. Check the gender in a dictionary (svenska.se, Lexin); don't guess.
   - **Phrases and sentences** stay as given: `Jag är lärare`, `Vad jobbar du med?`.
   - Adjectives, adverbs, pronouns and particles stay bare: `duktig`, `hemma`, `min`, `jätte-`.
3. A word is **already present** if its core form matches an existing word. The core form is the lowercase word without a leading `en `/`ett `/`att ` and trailing punctuation or `-`; CI uses the same rule. Skip present words, and name them in the section `note` ("… уже есть в прошлых уроках") so the user knows they weren't lost.
4. Everything else is new and goes into the new lesson.
5. If a row has no translation, write one yourself and say so in the report.

### 4. Create the lesson

1. Take the next number from `lessons/index.json` and a short Swedish slug: `lessons/07-mat/`.
2. Write `lessons/<id>/lesson.json` (format in *Reference*). Group words into `sections` by topic or source ("Глаголы", "Из упражнения C", "Для перевода").
3. If there's a book exercise or worksheet, add it to `exercises` (step 6).
4. Optional: `notes.html` with short theory **in your own words**, in Russian. Add a drill if the topic suits multiple choice (verb forms, prepositions, pronouns).
5. Append the folder name to `lessons/index.json`.
6. Keep lesson.json compact like the existing lessons: one line per word, drill item and exercise part.

Commit all files in **one commit** (GitHub MCP `push_files`) to `main` in `liamniou/learn-swedish`, with a message like `Add lesson 7: <topic> (<book page>)`.

### 5. Listening tracks (partly 🖥 host only)

The server streams audio from a private mapping on eva00, so you can't add it fully:
- Add an `audio` entry with the id `rivstart-a1a2-k<chapter>-<track, 2 digits>`. The chapter is "KAPITEL N" in the page footer, and the track is the `((N))` printed next to the exercise. Reference it from the exercise with `"audio": "<id>"`.
- Tell the user: **"Track `<id>` needs mapping on eva00 (AGENTS.md → Textbook audio)."** Until then the player shows «Не удалось загрузить аудио».
- You can't hear the track. Ask the user for the answers or a transcript, or leave the parts unscored (no `answer`).

### 6. Book exercises

- Retype only the exercise needed, never whole pages.
- Map the task type to a part type: tick boxes → `check`, gaps → `blanks`, write or translate sentences → `write` with model `answer` variants.
- For gaps with a first-letter hint (`jag k______`), keep the letter in the text and accept both the rest and the whole word: `jag k{{ommer|kommer}}`.
- For translations, list **every** reasonable variant (pluggar/studerar, i dag/idag, different word orders), and use `note` to explain grammar the learner hasn't covered yet.
- You won't have the answer key. Derive answers from the word box and the context, and tell the user which ones are uncertain.

### 7. Check CI

Pushing to `main` runs the **Build and publish image** workflow. Check it with GitHub MCP (`actions_list`, `actions_get`, `get_job_logs`) on `liamniou/learn-swedish`:
- Job `validate` runs `node scripts/validate.mjs`. On failure its log lists each problem (`✗ <lesson> …`): a missing `pron`, a duplicate word, a bad exercise, an unlisted folder. Fix them and push again.
- Job `build` publishes the image. Its log contains `IMAGE_REF=ghcr.io/liamniou/learn-swedish:<tag>@sha256:<digest>`.

### 8. Deploy

In `liamniou/gitops`, file `eva00/learn-swedish/compose.yaml`, replace the `image:` value with that `IMAGE_REF` (tag **and** digest). Change nothing else. Commit to `main` with the message `learn-swedish: <tag>`. doco-cd on eva00 redeploys within about a minute. You can't reach the server; a green build plus the gitops commit is enough.

### 9. Report to the user (in Russian, briefly)

- The lesson name and what's in it: the number of new words, exercises and drills.
- Sheet words skipped as duplicates, and where they already are.
- Translations you wrote yourself, and uncertain exercise answers.
- Pending 🖥 host-only steps, e.g. audio mapping.

## Writing words

```json
{"sv": "att sitta", "ru": "сидеть", "pron": "си́тта", "hint": "jag sitter [си́ттер]", "ex": "Vi sitter i parken.", "exRu": "Мы сидим в парке."}
```

- `ru`: Russian translation, with several meanings separated by `;`.
- `pron` (**required**): Cyrillic pronunciation without `att`/`en`/`ett`. On words of two or more syllables, put a stress mark (combining acute U+0301) after the stressed vowel. Notation:
  - `ɧ` for the sj sound: sj, skj, stj, sk before e/i/y/ä/ö, and -tion/-sion → `ɧун`.
  - `щ` for the tj sound: tj, kj, and k before e/i/y/ä/ö in a stressed syllable. g before those vowels → `й`.
  - `ŋ` for ng, and for g in gn (`regn` → `рэŋн`).
  - `(р)` for the near-silent r in rn/rt/rd/rl (`barn` → `ба(р)н`); rs → `ш`.
  - `(г)` for the near-silent g in final -ig (`trevlig` → `тре́вли(г)`).
  - Long u → `ю`, short u → `у`. Long o → `у` (`bo` → `бу`), short o and å → `о`. ä → `э`, ö → `ё`, y → `ю`.
  - dj, gj, lj, hj → `й` **only at the start of a word** (`kedja` → `ще́дья`).
- `hint`: for verbs, the present form and its pronunciation (`jag bor [бур]`). Otherwise a short pronunciation or grammar tip. Double-check the rule: a wrong hint teaches a wrong rule.
- `ex` / `exRu`: a short, natural, correct Swedish sentence using simple grammar, with its Russian translation. Include both or neither.

## Content guidelines

- All titles, notes and translations are in **Russian**. Book instructions (`task`) stay in Swedish, with a Russian `taskRu`.
- `date` is the day the homework was given (YYYY-MM-DD).
- Credit sources in `sources` (`Rivstart A1+A2 Övningsbok (Natur & Kultur), стр. 13`, `Список слов из домашнего задания`). Never add URLs to book content.
- `notes.html` is an HTML fragment (no `<html>`/`<body>`). Use `<h2>`, `<p>`, `<ul>`, `<table>` and `<div class="callout">`. Wrap Swedish in `<i lang="sv">`. Write it in your own words; don't copy the book's FOKUS boxes.

## Reference: lesson.json

```jsonc
{
  "title": "Правила чтения",          // Russian title (shown in the UI)
  "titleSv": "Uttalsregler",          // optional
  "date": "2026-10-25",               // date homework was given, YYYY-MM-DD
  "summary": "…",                     // optional, one or two sentences
  "notes": "notes.html",              // optional theory fragment in the same folder
  "audio": [{ "id": "rivstart-a1a2-k1-03", "label": "Трек 3 · упр. H, стр. 11" }],  // optional in-page players; ids only, never URLs
  "sources": [{ "label": "…", "url": "…" }],
  "sections": [
    {
      "title": "Упражнение № 2",
      "note": "optional",
      "words": [
        {
          "sv": "ett hjärta",          // nouns WITH en/ett, verbs WITH att
          "ru": "сердце",
          "pron": "йэ́(р)та",           // REQUIRED: Cyrillic pronunciation, stress with ́
          "hint": "hj → [й]",          // optional pronunciation or grammar hint
          "ex": "Mitt hjärta slår snabbt.",  // optional example sentence (simple, correct Swedish)
          "exRu": "Моё сердце бьётся быстро."
        }
      ]
    }
  ],
  "exercises": [                       // optional written book exercises (answers saved, re-openable)
    {
      "id": "f",                       // stable, a-z0-9-
      "title": "Упр. F (стр. 14): Vilka ord hör du?",
      "audio": "rivstart-a1a2-k1-05",  // optional player above the task
      "task": "Lyssna. Vilka ord hör du? Kryssa för rätt alternativ.",  // book instruction (Swedish)
      "taskRu": "…",
      "parts": [
        { "label": "1", "type": "check", "options": ["pensionär", "kock"], "answer": ["kock"], "note": "shown after checking" },
        { "label": "2", "type": "blanks", "text": "Ravi kommer från {{Indien}}. Han talar {{engelska|English}} och {{}}." },
        { "label": "3", "type": "write", "prompt": "Skriv 5 exempel med inte.", "rows": 5 },
        { "label": "4", "type": "write", "prompt": "Я не понимаю учителя.", "rows": 2,
          "answer": ["Jag förstår inte läraren.", "Jag förstår inte min lärare."], "note": "…" }
      ]
    }
  ],
  "drills": [                          // optional multiple-choice drills
    {
      "title": "Как читается выделенное?",
      "items": [
        { "word": "känna", "focus": "k", "ru": "знать", "answer": "[щ]",
          "options": ["[к]", "[щ]", "[ɧ]", "[х]"], "why": "k перед ä → [щ]" }
      ]
    }
  ]
}
```

Use `exercises` whenever the book task is written (tick, fill in, write). Part types:

- `check`: tick boxes. `answer` lists the correct options.
- `blanks`: `{{answer|alternative}}` is a checked gap, `{{}}` is a free gap (saved, not checked).
- `write`: free text. Without `answer` it's only saved. With `answer` (model variants, e.g. translations) the answer is compared with the closest variant. An exact match (ignoring case and punctuation, `idag` = `i dag`) is counted. Otherwise the differing words are highlighted and the user can press «Засчитать». List all reasonable variants, and in `note` explain grammar the learner hasn't covered yet (e.g. definite forms).

Answers autosave as a draft. "Проверить" marks right and wrong answers, and the exercise stays viewable with them until the user edits or clears it.

A drill can be tied to a track: `"audio": "<audio id>"` plus an optional `"intro"`. The player then sits above the questions and keeps playing between them. Use `"ordered": true` so questions follow the recording.

`drills` are generic. The `focus` substring is highlighted in `word`, so the same structure works for grammar questions (e.g. word = sentence with a gap, focus = "___"). Each drill gets its own button on the lesson page. Set `"ordered": true` on a drill to keep item order (e.g. answers that follow an audio track).

## Textbook audio (🖥 host only)

The repo and the GHCR image are public, so never commit textbook audio, scans, transcripts or direct audio URLs. Audio plays inside the portal through `/api/audio/<id>`. The server resolves the id on eva00 under `/home/lestar/_volumes/learn-swedish/data/`:

- `audio/<id>.mp3`, if present, is served directly (with seeking).
- Otherwise `audio-sources.json` (`{ "<id>": "https://…" }`) maps the id to an upstream URL, which the server streams.

To add a track (needs a browser logged in to NoK and SSH to eva00):

1. Sign in to the NoK portal with the `konto.nok.se` item from Vaultwarden.
2. Open the chapter's *Ljudfiler* page and play the track.
3. Read the `files.nokportalen.se/audios/transcoded/<uuid>` URL from the page's network requests.
4. Add it to `audio-sources.json` on eva00 (`ssh lestar@192.168.0.237`).

Track ids: `rivstart-a1a2-k<chapter>-<track, 2 digits>`. The track number is the ((N)) printed in the book next to the exercise. The DOM or network order on the Ljudfiler page doesn't match track order. To map a track to its file, hook `HTMLMediaElement.prototype.play` in the page, click that track's play button, and record `currentSrc`.

The *Hörförståelsetexter* PDF in the extra material (Hörförståelsetexter → Ladda ner) has transcripts for checking answers. Its headings are `<textbook section> <exercise letter>`, e.g. `3 F` = section 3, exercise F, not track numbers.

## Users (🖥 host only)

Users and PINs live only on eva00 in `/home/lestar/_volumes/learn-swedish/data/users.json`, never in git (the repo, image and gitops repo are all public):

```json
{ "users": [ { "id": "stas", "name": "Stas", "pin": "1234" }, { "id": "marina", "name": "Marina", "pin": "5678" } ] }
```

- `id` is lowercase a-z0-9-, `pin` is 4–8 digits. The server re-reads the file when it changes, so no restart is needed.
- Changing a PIN logs that user out on all devices. Removing a user blocks login but keeps `data/users/<id>/`.
- Each user's progress is in `data/users/<id>/state.json`, with daily snapshots next to it. The pre-users `data/state.json` was migrated to the first user (`stas`) and kept as `state.legacy.json`.
- `data/session-secret` signs login cookies. Deleting it logs everyone out.
- After 5 wrong PINs from one IP, login is locked, starting at 30 s and growing to 15 min.

## Local tooling (agents with a shell)

- `node scripts/validate.mjs` is the same check CI runs.
- `python3 scripts/format-lessons.py lessons/*/lesson.json` keeps lesson files at one line per word, item or part.
- Run locally: `mkdir -p data && echo '{"users":[{"id":"dev","name":"Dev","pin":"0000"}]}' > data/users.json && node server/server.mjs` (http://localhost:8080).
- Get the deploy value: `gh run view <run-id> --log | grep -o 'IMAGE_REF=.*'`.

## Progress keys (don't break them)

Progress is stored per user on eva00 (`data/users/<id>/state.json`). Keys:
- Word progress: `lessonId/sv|direction`.
- Drill results: `lessonId#drillTitle`, or `lessonId#id` if the drill has an `id`.
- Written answers: `lessonId#exerciseId`.

Renaming any of these resets progress, so give a drill an `id` before renaming its title. Don't change the entry shape (`box`, `due`, `right`, `wrong`, `t`) without migrating every user's `state.json`.
