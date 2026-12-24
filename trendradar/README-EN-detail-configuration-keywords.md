# TrendRadar keyword configuration — worked examples

Detail for `README-EN-detail-configuration.md` §2, which holds the syntax table, priorities, and rules. This file keeps only the worked examples and tuning advice for `config/frequency_words.txt`.

## Basic syntax examples

Normal words — any one matches:

```txt
Huawei
OPPO
Apple
```

Required word `+word` — a normal word and the required word must both appear:

```txt
Huawei
OPPO
+phone
```

Filter words `!word` — excluded even if a keyword matches:

```txt
Apple
Huawei
!fruit
!price
```

Count limit `@number`:

```txt
Tesla
Musk
@5
```

Global filter — typical uses: clickbait words, marketing words, whole topics to ignore.

```txt
[GLOBAL_FILTER]
advertisement
promotion
marketing
shocking
clickbait

[WORD_GROUPS]
technology
AI

Huawei
HarmonyOS
!car
```

- ❌ "Advertisement: Latest tech product launch" — contains global filter "advertisement"
- ✅ "Tech company launches new AI product" — matches "technology" group
- ✅ "AI technology breakthrough draws attention" — matches "AI" in the "technology" group

## Regex `/pattern/`

Substring matching is convenient for Chinese but false-positive prone in English (`ai` matches inside `training`); regex is the precise alternative.

| Need | Regex | Notes |
|---|---|---|
| Word boundary | `/\bword\b/` | `/\bai\b/` matches "AI", not "training" |
| Non-letter boundary | `/(?<![a-z])ai(?![a-z])/` | Looser; suits mixed Chinese-English |
| Start match | `/^breaking/` | Title starts with "breaking" |
| End match | `/release$/` | Title ends with "release" |
| Multiple options | `/apple\|huawei\|xiaomi/` | Any one; note escaped `\|` |

```txt
/(?<![a-z])ai(?![a-z])/
artificial intelligence
```

- ✅ "AI is the future", "Hello ai here", "Artificial intelligence grows rapidly"
- ❌ "Resistance training is important", "The maid cleaned the room"

Combined with normal and filter words:

```txt
/\bai\b/
artificial intelligence
machine learning
!advertisement
```

Can't write regex? Ask an AI: "I need a Python regex to match the word "ai" but not match "ai" in "training". Please give me the regex in `/pattern/` format without extra explanation." Expect something like `/(?<![a-zA-Z])ai(?![a-zA-Z])/`.

## Display name `=> alias`

```txt
/(?<![a-zA-Z])ai(?![a-zA-Z])/ => AI Related
artificial intelligence
```

Displays as **AI Related**, instead of `(?<![a-z])ai(?![a-z]) artificial intelligence`.

## Groups: empty lines matter

```txt
iPhone
Huawei
OPPO
+launch

A-shares
Shanghai Index
Shenzhen Index
+fluctuation
!prediction

World Cup
Euro Cup
Asian Cup
+match
```

Group 1, phone launches (brand + `launch`): ✅ "iPhone 15 officially launched with pricing", "Huawei Mate60 series launch livestream", "OPPO Find X7 launch date confirmed"; ❌ "iPhone sales hit record high" (no "launch").

Group 2, stock market (index word + `fluctuation`, excluding `prediction`): ✅ "A-shares major fluctuation analysis today", "Shanghai Index fluctuation reasons explained"; ❌ "Experts predict A-shares fluctuation trends" (filter word), "A-shares trading volume hits new high" (no "fluctuation").

Group 3, football (cup + `match`): ✅ "World Cup group stage match results", "Euro Cup final match time"; ❌ "World Cup tickets on sale" (no "match").

## Tuning advice

Broad to strict: start broad (`Artificial Intelligence` / `AI` / `ChatGPT`), add a required word (`+technology`) when mismatches appear, then filter words (`!advertisement`, `!training`) when noise appears.

Avoid one overloaded group (many brands + several `+` + several `!`). Split into precise groups instead, e.g. `Huawei`/`OPPO`/`+new product`, then `Apple`/`Samsung`/`+launch`, then `phone`/`sales`/`+market`.

## Sorting and count limits combined

Sorting example: config order A, B, C with counts A(3), B(10), C(5) displays B→C→A when `sort_by_position_first` is `false`, A→B→C when `true`. Combined with per-group caps:

```yaml
report:
  sort_by_position_first: true
  max_news_per_keyword: 10
```

```txt
Tesla
Musk
@20

Huawei

BYD
@5
```

Displays in config order: Tesla (20) → Huawei (global 10) → BYD (5).
