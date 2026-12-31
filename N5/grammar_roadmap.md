# Remaining JLPT N5 Grammar Roadmap

Dependency-ordered tracker for remaining JLPT N5 grammar items.

**Baseline checked:** `N5/N5.tex`, `N5/mistakes_and_learning_pts/weak_areas/MAP.md`, `N5/mistakes_and_learning_pts/weak_areas/class_raw_notes.md` (as of 2026-12-15).

**Already covered (excluded below):**
`は` / `が` / `を` / `に` / `で` / `へ` / `と` / `や` / `から〜まで`, `です` / `ます` 4-way grids, `い` / `な` adjectives + `〜くて` / `〜で`, `あります` / `います`, `こそあど`, `より` / `と同じ`, `〜が欲しい` / `〜たい`, `だけ` / `しか〜ない`, `あまり` / `全然` + negative, Q-word + `も` + negative, Q-word + `か`, `あげる` / `くれる` / `もらう`, `ます`-stem + `に行きます`, `から` (reason), `よ` / `ね`.

## Workflow & Frontier Rules

1. **Follow Phase 1 → 7 dependency order** when introducing new grammar outside class.
2. **Respect sensei's frontier:** Do not auto-inject Phase 7 items (`〜んです`, noun modification) during live `N5/class_mode.md` sessions unless the user explicitly asks outside class.
3. **Sync with existing files:** When each item is studied and tested, add notes to `N5/N5.tex` → `\section{Grammar}` and log `new` / `shaky` / `solid` / `mastered` status into the matching situational file under `N5/mistakes_and_learning_pts/weak_areas/` + `MAP.md`.

## To-Do Table (Ordered by Dependency)

| Phase | Grammar Form | Function / Meaning | Depends On | Repo Status |
|---|---|---|---|---|
| 1. Foundations | Verb Groups (G1 う / G2 る / Irregular) | Identify group before conjugating | `ます`-form | Introduced, untested (2026-12-15) |
| 1. Foundations | Dictionary form (辞書形) | Plain non-past (`飲む`, `食べる`) | Verb groups | Untouched |
| 1. Foundations | `ない`-form | Plain negative (`飲まない`, `食べない`) | Verb groups | Shaky (2026-12-17: 3/4; `飲まない` miss; cold mixed + irregulars next) |
| 1. Foundations | `た`-form | Plain past (`飲んだ`, `食べた`) | Verb groups / `て`-form | Untouched |
| 2. `て`-Form Core | `て`-form conjugation rules | `って`/`んで`/`いて`/`いで`/`して` | Verb groups | Shaky (2026-12-31: `読みて`→`読んで` slip; `買って`/`帰って`/`書いて` under speed) |
| 2. `て`-Form Core | `〜てください` | Polite request ("please do") | `て`-form | Logged `new`, undrilled |
| 2. `て`-Form Core | `〜ています` | Ongoing action & resultant state | `て`-form | Shaky (2026-12-26: `〜しました` vs `〜ていました` understood, brief `shite shimashita` slip; 12-23 trailing `か`) |
| 2. `て`-Form Core | `〜てもいいですか` | Asking permission ("may I?") | `て`-form | Logged `new`, undrilled |
| 2. `て`-Form Core | `〜てはいけません` | Prohibition ("must not") | `て`-form | Shaky (2026-12-15: dropped `は`, `行きます` slip) |
| 2. `て`-Form Core | `〜て、〜` / `〜てから` | Action chaining / "after doing X" | `て`-form | Shaky / progressing (2026-12-31: 6-step chain + noun omission + final-verb tense; occasional `そして` reset) |
| 3. Polite Requests | `〜ましょう` / `〜ましょうか` | "Let's..." / "Shall I/we...?" | `ます`-stem | New (spontaneous `〜ましょう` 2026-12-15; `〜ましょうか` untouched) |
| 3. Polite Requests | `〜ませんか` | Polite invitation ("won't you?") | `ます`-stem | Untouched |
| 3. Polite Requests | `〜ないでください` | Negative request ("please don't") | `ない`-form | Untouched |
| 4. Ability & Rules | `〜ことができます` | Core N5 "can do X" | Dictionary form | Untouched (N4 `可能形` started) |
| 4. Ability & Rules | `〜なければなりません` | Obligation ("must / have to") | `ない`-form | Untouched |
| 4. Ability & Rules | `〜なくてもいいです` | No obligation ("don't have to") | `ない`-form | Untouched |
| 4. Ability & Rules | `〜たことがあります` | Past experience ("have done X") | `た`-form | Untouched |
| 5. Time & Aspect | `もう〜ました` / `まだ〜ていません` | "Already did" / "haven't yet" | `て`-form | Untouched |
| 5. Time & Aspect | `〜まえに` / `〜あとで` | "Before doing X" / "after doing X" | Dict form / `た`-form | Untouched |
| 5. Time & Aspect | `〜とき` | Temporal clause ("when...") | Plain forms | Untouched |
| 5. Time & Aspect | `〜ながら` | Simultaneous action ("while...") | `ます`-stem | Untouched |
| 5. Time & Aspect | `までに` vs `まで` | Deadline ("by") vs duration ("until") | Time particles | Untouched |
| 5. Time & Aspect | `ぐらい` vs `ごろ` | Approx. quantity/duration vs clock time | Numbers/time | Untouched |
| 6. Comparisons | `AとBとどちらが〜` / `Aのほうが〜` | Choosing between two items | `より` / `と同じ` | Untouched |
| 6. Comparisons | `〜の中で〜が一番〜` | Superlative ("the most among...") | Adjectives | Untouched |
| 6. Comparisons | `〜が好き・嫌い・上手・下手` | Preferences & skill (with `が`) | `な`-adjectives | Untouched |
| 7. Clauses & State | `〜なります` (`〜く` / `〜に`) | Change of state ("become...") | `い`/`な` adj, nouns | Untouched |
| 7. Clauses & State | `〜たり〜たりします` | Representative actions ("do X, Y, etc.") | `た`-form | Untouched |
| 7. Clauses & State | `〜つもりです` | Intention ("plan to...") | Dict / `ない`-form | Untouched |
| 7. Clauses & State | `〜の` / `〜こと` nominalizer | Turning a verb into a noun | Dictionary form | Untouched |
| 7. Clauses & State | `〜ので` / `〜でしょう` | Softer "because" / "probably" | Plain forms | Untouched |
| 7. Clauses & State | Noun modification (relative clauses) | `コンビニで買った飲み物` | Plain forms | Untouched (Listening Stage 5) |
| 7. Clauses & State | `〜んです` / `〜のです` | Explanatory tone | Plain forms | Explicitly deferred (`MAP.md`) |
