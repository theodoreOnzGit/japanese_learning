# Weak Areas — Map

**Read this file first.** It lists everything currently tracked, one line per
item. Open an individual theme file only when you need the detail on that item.
Same convention as `resources/MAP.md`.

Organised by **situation/theme**, then by **JLPT level** within each file, with a
**mastery label** on every entry.

## Status labels

| Label | Bar | Quiz behaviour |
|---|---|---|
| `new` | logged, never tested | high priority |
| `shaky` | missed, or needed a hint | **highest priority** |
| `solid` | 2+ correct unaided | occasional |
| `mastered` | 3+ correct unaided, spanning **2+ separate dates**, incl. **≥1 spontaneous use** | dormant — spot-check ~quarterly |

**Spacing beats count.** Two correct answers ten minutes apart is one data point,
not two — same-session repetition measures short-term memory. Promotion to
`mastered` requires evidence across *different days*.

**"Spontaneous"** means used in a sentence of the user's own, unprompted, when
that item wasn't the drill — not producing it correctly right after being told
the answer.

**Caveats.** Claude can't see what happens outside this chat, so spacing evidence
is only as good as what gets logged. Per `../../quiz_mode.md`, a *slow* or
*re-derived* correct answer counts as a soft miss — it stays `solid` rather than
promoting. Nothing is deleted at `mastered`; it just goes dormant.

## Theme files

### [shopping.md](shopping.md)
Buying, comparing, trying on, asking staff.
- `shaky` お金 (おかね) — misread as おきん; 金 has two readings
- `shaky` 安い — missing は on ホテルは安いですね
- `shaky` より / と同じ — comparison; word order; 1× clean unaided use 2026-08-06, one more clears it
- `new` 買います — and its potential 買えます
- `new` スーパー + clipped loanwords (パソコン, コンビニ…)
- `new` 〜屋 shop suffix — 八百屋（やおや）, パン屋, 花屋…
- `new` 試着 — trying clothes on; 試着室 not 着替え室
- `new` 〜てもいいですか — asking permission
- `new` 〜てみる — trying something out
- `new` もっといいの（が）ありますか
- `new` Ordering word order — [item]を[counter]お願いします, not [counter][item]ください
- `new` 少々お待ちください / お待たせいたしました — service set phrases

### [travel_and_transport.md](travel_and_transport.md)
Trains, routes, going and returning.
- `shaky` **に vs を with 乗る / 降りる — 4 failed attempts, most-missed item**
- `shaky` 入る / 帰る / 戻る — mixed up; 入る is a sneaky う-verb
- `shaky` 速い vs 早い — same reading はやい
- `shaky` から〜まで + そして — 1× correct unaided
- `new` 行きます + 〜館 buildings (美術館, 図書館, 映画館…)
- `new` に with point-in-time, NOT with duration
- `new` そのうち + いました (not ありました)
- `new` 行きます purpose-of-motion — ます-stem + に + 行きます (およぎに行きます)
- `new` 上高地 / ダイビング・潜水・飛び込みます / 登ります — Nagano trip vocab
- `new` どこ／どの／まで／たい for asking directions; どの vs どちら vs どれ
- `new` て-form linking a direction instruction (まっすぐ行って、左です)

### [gifts_and_giving.md](gifts_and_giving.md)
あげる/くれる/もらう, and the customs around gifting. **Densest topic.**
- `shaky` The giving/receiving trio — direction decides the verb
- `shaky` 私にあげました is ALWAYS wrong
- `shaky` Extends to family / in-group (内 uchi)
- `shaky` The double に — time vs recipient vs source
- `new` 〜てもらう — receiving an *action*
- `new` Keigo ladder — さしあげる / いただく / くださる
- `new` 旧正月 / お年玉 vocab
- `new` *Cultural:* バレンタインデー / ホワイトデー — 本命 vs 義理
- `new` *Cultural:* お年玉; 正月 vs 旧正月
- `new` *Cultural:* 内/外 (uchi/soto) as an obligatory viewpoint
- `new` *Cultural:* hierarchy dictates verb choice (keigo)

### [presenting_and_formal.md](presenting_and_formal.md)
Talks, openings and closings, opinions, addressing a teacher.
- `shaky` **ありがとうございます vs ございました — missed in *both* directions on 2026-08-01**
- `new` 〜と思います — opinion vs fact; the plain-form trap
- `new` お / ご honorific prefixes on nouns
- `new` 何か + は for softening a question
- `new` ご清聴ありがとうございました — presentation-specific closing
- `new` Formal sentence-final か must be explicit, not just rising intonation
- `new` 自分で
- `new` AI (エーアイ) / 人工知能 + 使う; disclosing AI use to a teacher
- `new` 思い出 — memories
- `new` Hotel check-in exchange — お名前/一泊/朝食/鍵/お部屋番号/かしこまりました/承知しました/〜でよろしいですか
- `new` もう一度お願いします — asking for repetition
- `new` *Cultural:* audience/teacher as 外 (out-group)

### [people_and_politeness.md](people_and_politeness.md)
Pronouns, family terms, compliments.
- `new` Self-intro vocab — 出身 / 趣味 / 大好き, spontaneously constructed 2026-08-07
- `solid` Family terms — 父 vs お父さん (first clean spontaneous 内/外 use)
- `shaky` Responding to a compliment
- `new` 国 / お国はどちらですか — asking where someone's from
- `new` First-person pronouns — 僕 / 私 / 俺 / わたくし / あたし
- `new` *Cultural:* accepting vs deflecting compliments (謙遜)

### [everyday_conversation.md](everyday_conversation.md)
Reactions, agreeing and refusing, joining ideas.
- `shaky` Interjections へえ / え〜 / えっ / ええ — quiz miss on へえ
- `new` **いいです is ambiguous — "yes fine" *or* "no thanks"**
- `new` と vs や — exhaustive vs representative "and"
- `new` ほんとに / ほんとうに — casual clipping; used correctly 2026-08-01
- `new` *Cultural:* 歌舞伎 — 女形, 隈取, 見得; vs 能
- `new` こちら / そちら / あちら / どちら — the polite こそあど
- `new` わかりました (past) vs わかりません (present)
- `new` アルバイト ← German *Arbeit*; the German-loanword set
- `new` **お疲れさまでした** — sign-off; past = completed effort; ご苦労さま is downward-only
- `new` ひま (暇) — free/not busy; な-adj, vs い-adj 忙しい
- `new` だめ (駄目)
- `new` すっかり
- `new` 正解（せいかい）です — "that's correct" (asked 2026-12-15)
- `new` どんな〜 / 曲（きょく） — missed `どんな曲` in audio-only listening (2026-12-21)
- `new` リスニングの練習をお願いします — active recall (2026-12-23)
- `new` 簡単な会話 / 簡単（かんたん） vs 難しい（むずかしい） — introduced/confirmed (2026-12-24)

### [food_and_drink.md](food_and_drink.md)
Eating, ordering, describing food and temperature.
- `new` **つめたい vs さむい** — cold-to-touch vs cold-air (and 熱い/暑い mirroring it)
- `new` なし（梨）— pear; homophone with 無し "without"
- `new` Hotel breakfast vocab — 朝ごはん, 魚, 卵焼き, みそしる…
- `new` 朝食 vs 朝ごはん — formal vs everyday register; メニュー
- `new` *Cultural:* いただきます / ごちそうさまでした

### [numbers_time_dates.md](numbers_time_dates.md)
Counting, counters, dates. **Extra quiz weight per `quiz_mode.md`.**
- `shaky` Days of the month — 1–10, 14, 20, 24 are irregular
- `shaky` Months — 4月 しがつ / 7月 しちがつ / 9月 くがつ
- `shaky` Counters (助数詞) — broadly weak, not narrowly; 人 AND 本 both re-missed 2026-08-07; 2026-12-23 asked for `3本` of practice instead of `3問` / `3回` / `3つ`
- `new` Large numbers — 300 さんびゃく, 600 ろっぴゃく, 800 はっぴゃく…
- `new` Decimals — てん
- `new` Relative days — きのう set; no particle
- `new` Relative weeks — 先週/今週/来週; 先・今・来 across units
- `new` 週末 — 先週末/今週末/来週末; は on time words is fine
- `new` Relative years — 今年 ことし; 年 reads ねん or とし
- `new` 一日中 — "all day"; suffix, no particle
- `new` 泊 counter (いっぱく/にはく/さんぱく) — 1× spontaneous correct use 2026-08-30
- `shaky` 午前 (AM) vs 午後 (PM, incl. night hours like 午後十時) — needed clarification on 2026-12-20
- `shaky` Frequency expressions (`〜回` / `週に〜回`) — said `2から3まで、晩` instead of `週に2、3回` (2026-12-21)
- `new` 夜 (よる) vs 晩 (ばん) — target vocab (2026-12-21)

### [describing_and_sentence_building.md](describing_and_sentence_building.md)
Conjugation grids, adjectives, connectors, positions.
- `new` **が vs は — new information sits before が, after は**; は/が never stack (miss: ご質問がはありますか, 2026-08-06)
- `new` **が / でも / けど — "but"**; が-conjunction vs が-subject disambiguated by position
- `shaky` **Location particle dropped before place names — 3 instances** (plus 2026-12-23 `カフェを` instead of `カフェで` & dropped `駅へ`)
- `shaky` **い / な adjective conjugation — full grid** — な-adjectives solidifying (安全でした ✓, held up again 2026-08-07); い-adjective past (かった/くなかった) is the consistent blocker across 3 sessions, incl. dropped sokuon and かった→かつ mispronunciation ("takakatsu")
- `shaky` です past でした + **the い-adjective trap** (quiz miss 2026-07-25)
- `shaky` Positional nouns — 上/下/中/前/後ろ/横/隣/近く/間
- `shaky` 多い / 少ない — misread as すきない; predicative (人が多い), not 多い人
- `shaky` Potential form (可能形) — Group 1 (-emasu) vs Group 2 (-raremasu) confusion (2026-12-15 miss: `よられます` for `読めます`); needs production contrast
- `shaky` ます-form four-way grid — 2026-12-21 tense-matching miss (`本を読みます` instead of `読みました`)
- `shaky` **だけ / しか〜ない — "only"** — recognized but not yet producible unaided (すししか食べません, 2026-08-06)
- `new` 両親 / ご両親 — parents
- `new` **あまり / 全然 + negative** — negative-polarity family; あまり softens, 全然 is blunt
- `shaky` **Qn word + も + negative** — recognized but not yet producible unaided (何も分かりません, どこも行きません, 2026-08-06)
- `new` 測る / 高度
- `new` **Connector map** — と/や nouns · 〜くて い-adj · 〜で な-adj · て-form verbs · そして/でも/が sentences (sensei: と for adjectives is だめ)
- `new` 〜くて — い-adjective connector
- `new` で — linking form of です
- `new` に興味がある + から reason clause
- `new` から — one particle, four jobs (origin / time / range / reason)
- `new` 〜が欲しい / 〜たい — the が shift
- `new` まず — "first (of all)"; not まずい
- `new` 〜てください — polite request (て-form + ください)
- `new` 〜んですけど — deferred; harder than plain たい, hold off introducing
- `shaky` て-form conjugation rules — 2026-12-31: 6-step chain ✓, slipped `読みて`→`読んで` & `買って`/`帰って`/`書いて` under speed
- `shaky` 〜ています / 〜ていました (ongoing/resultative state) — 2026-12-23 trailing `か`; 2026-12-26 `中断しました` vs `中断していました` (brief `shite shimashita` slip)
- `shaky` 〜てはいけません (prohibition) — dropped は and slipped 行きます→いけません on 写真を撮ってはいけません (2026-12-15)
- `new` 〜ましょう ("let's...") — spontaneous 続けましょう / 休みましょう (2026-12-15); 〜ましょうか untested
- `shaky` ない-form (plain negative) — 3/4 on 2026-12-17 (買わない/行かない/食べない ✓; missed 飲みます→飲みない); needs cold mixed + irregulars

### [clothing.md](clothing.md)
Which verb goes with which garment. **Survived a full round without sticking.**
- `shaky` 着ます vs はきます — the waist line
- `shaky` かぶります / かけます / します / つけます (class notes say かくます — wrong)
- `new` 着ます and 来ます are homophones — likely the real cause

### [nuclear_and_science.md](nuclear_and_science.md)
The user's own subject; source of the Fukushima deck.
- `shaky` 放射線 vs 核エネルギー — quiz miss, substituted one for the other
- `shaky` 科学者 — garbled as くがくがくしゃ (2026-07-25); drilled cleanly 2026-12-24
- `shaky` 原子力科学者（げんしりょくかがくしゃ） — needed prompt, drilled via chunking (2026-12-24)
- `shaky` 中断（ちゅうだん） — reset reading from tutor slip `shūdan` (`集団`, 2026-12-26)
- `new` 核分裂（かくぶんれつ） — recalled/pronounced accurately (2026-12-24)
- `new` Hamaoka news vocab — 原子力規制委員会 / 安全審査 / 耐震設計 / 改竄 / 冷却系（・冷蔵庫） / 基準地震動 (2026-12-26)
- `new` 原発 (げんぱつ)
- `new` 線量計 / 調べる / 危険 / どのくらい
- `new` 核 vs 原子 vs 原子力
- `new` Reading units and letters aloud
- `new` *Cultural:* talking about Fukushima; 風評被害

### [reading_traps.md](reading_traps.md)
Cross-cutting: homophones, multi-reading kanji, pronunciation.
- `shaky` **Six same-reading pairs logged since July — a pattern, not accidents**
- `shaky` 椅子 / いつ · 速い / 早い · 少ない / 好き
- `new` 着ます / 来ます · 梨 / 無し · 熱い / 暑い / 厚い
- `shaky` 金 — かね vs きん
- `new` 年 — ねん vs とし
- `new` 人 — ひと vs にん vs じん
- `new` 国 — くに vs こく/ごく
- `shaky` **おお vs おう long vowels** — 遠い written as とおおい; 多い interference
- `shaky` **Dropped morae in 4+ mora words** — とおおい · おもしかった · muzugashi, 3× on 2026-08-01
- `new` Irregular whole-word readings — 今日, 今年, 八百屋, 一人…
- `new` 双葉 vs 二子玉川 — place-name substitution risk (flagged by Gemini)
- `new` セオドウ／セオドア／テオドー — three renderings of "Theodore," settle on セオドア
- `new` 国境（こっきょう）— sokuon inserted in compound reading
- `new` まず vs まずい — one extra mora, unrelated meaning
- `new` かった (い-adj past) vs かつ／カツ — dropped sokuon drifting toward a different word; recurring 3rd session running ("takakatsu", 2026-08-07)
- `new` Pitch accent — untestable by transcript-only voice tools per ChatGPT's own admission (2026-08-07); treat feedback as rhythm/mora-timing, not verified pitch
- `shaky` 飲みます vs 読みます — read コーヒーを飲みます as よみます (2026-12-15)
- `shaky` 原子（げんし） vs 電子（でんし） — slipped to `tenshi` during rapid drilling (2026-12-24)
- `shaky` 中断（ちゅうだん） vs 集団（しゅうだん） — tutor modeled `shūdan` slip; reset to `ちゅうだん` (2026-12-26)
- `shaky` 買って / 書いて / 帰って — mix-up under speaking pressure (2026-12-31)

### [class_raw_notes.md](class_raw_notes.md)
The user's unedited class jottings, kept verbatim as source of truth, with
corrections appended without altering the original lines. **Also records
sensei's current teaching frontier** — what is expected, what is capped, and
what is beyond class — so explanations can be pitched to it during live lessons.

## Current priorities

Highest-value drilling right now, by evidence:

1. **に vs を with 乗る / 降りる** — four failed attempts (most recently
   substituting から for で at the station, 2026-08-06), still not automatic.
2. **ありがとうございます vs ございました** — missed in both directions in a
   single session (2026-08-01).
3. **着ます vs はきます** — re-asked from scratch a week after being taught.
4. **Counters, broadly** — a 2026-08-06 session suggested 人 and the
   irregulars/large-numbers were solid with only 本 weak, but a 2026-08-07
   session re-missed 人 (ふたり, さんにん) on top of 本 (ろっぽん, はっぽん,
   ななほん). Don't narrow the drill — keep the whole counter set in rotation.
5. **い-adjective past forms (かった/くなかった)** — the confirmed blocker
   within the adjective grid, consistent across 3 separate sessions now
   (2026-07-25, 08-06, 08-07). な-adjectives (安全でした, 有名でした) are
   holding up well by contrast. Two recurring pronunciation-level errors:
   dropped sokuon (たかかた) and かった→かつ drift ("takakatsu"). Per the
   user's own diagnosis: retrieval-under-pressure, not comprehension — needs
   spoken *production* drilling, not recognition.
6. **しか〜ない / question-word+も+negative** — same recognition-vs-production
   gap as #5: understood immediately once corrected, not yet producible
   unaided (2026-08-06).
7. **Natural ordering/phrasing over grammatically-possible phrasing** — e.g.
   ひとつコーヒーください (understandable) vs コーヒーを一つお願いします
   (natural). Needs more exposure to ready-made conversational chunks, not
   just grammar correctness. New as of 2026-08-07.
8. **Listening comprehension — new top priority, 2026-08-30.** The clearest
   weakness identified in a hotel/directions roleplay: production is now
   often ahead of listening. Short, familiar sentences land fine; longer or
   unfamiliar native-style responses (朝食は朝7時から10時までです。, formal
   hotel phrases like かしこまりました) needed breaking down. Future roleplay
   sessions should: introduce one new phrase at a time, repeat important
   phrases, slow down on request, break unfamiliar sentences into chunks —
   but keep escalating difficulty as comprehension improves, don't stay
   artificially easy forever.
9. **Vocabulary retrieval speed — cross-cutting, 2026-08-30.** Recurring
   pattern: "I know what I want to say, what's the word?" — a retrieval-speed
   gap, not a grammar gap (same diagnosis as #5's い-adjective issue, just
   applied to vocabulary). Roleplay's situational framing (vocabulary
   attached to a scenario, not an isolated flashcard) is specifically good
   for this — prefer it over vocab lists for these items.

**Strengths worth preserving, not just gaps** (2026-08-30 hotel roleplay):
spontaneous sentence construction (not just reciting memorized lines),
restaurant/hotel transactional Japanese (currently the strongest situational
category), asking for clarification when needed (何ですか／もう一度お願いします
— a genuine communication skill, not a failure), and correctly noticing
grammar patterns from exposure (続けます→続けてください, て-form chaining in
directions) before being told the rule explicitly.

**Roleplay handover summary (2026-12-26, NUS Japanese Level 2 pacing):**
- **Scenarios covered:** `喫茶店`, `コンビニ`, `うどん屋`, `そば屋`, breakfast,
  casual dining/park, hotel check-in, train travel, street directions, clothing
  descriptions (`〜ています`).
- **Priority split:** **High** — particle accuracy (`は`/`で`/`が`/`に`/`を`,
  `乗る`/`降りる`), spoken retrieval speed, `て`-form/`〜ています` descriptions.
  **Medium** — counters (`人`/`本`/`つ`/`個`/`匹`) & adj conjugations,
  `着る`/`履く` & nuance (`しか〜ない`, `だけ`, `あまり〜ない`, `から`,
  `じゃありません` vs `じゃないです`).
- **Session guidelines:** Stay in character in Japanese; prefer repetition
  over lecturing mid-turn; prioritize speed & particle accuracy over big new
  vocab batches. Next drills: 5-min particle/counter warm-up, timed checkout
  speed runs, `着る`/`履く` + `〜ています` descriptions.

**On pitch-accent claims from voice-mode tools:** treat as rhythm/mora-timing
feedback, not verified acoustic pitch analysis — ChatGPT itself says it
can't reliably diagnose pitch contours from a text session. See
`reading_traps.md` → Pronunciation.
