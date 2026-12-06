# anki-deck-factcheck

An agent skill for fact-checking a large Anki deck **oldest-first, in fixed
batches, without ever editing the wrong card**.

It was developed while fact-checking a personal quiz deck of more than
70,000 notes, where two failure modes kept recurring:

- **Reported note ids are unreliable.** Automated checkers report candidate
  errors by note id, but the ids are off by one or point at an adjacent
  note often enough that applying them blindly rewrites correct cards.
  This skill makes live re-verification of every id a hard rule.
- **Big checking jobs silently truncate.** A checker handed 250+ notes
  returns a report that cuts off mid-way. This skill caps slices at 125
  notes and treats a truncated report as an incomplete batch, never a
  result.

## How it works

1. Notes are processed oldest-first (ascending note id) in batches of
   1,000, with a progress file so work resumes across sessions.
2. Each batch is split into 125-note slices checked in parallel.
3. Every candidate error is re-fetched live from Anki and matched by text
   before it is proposed; unmatched items are listed as *unconfirmed*,
   never edited.
4. Facts are verified against primary or authoritative sources.
5. Findings are presented as two lists — confirmed errors and items
   needing judgement — and **nothing is edited until the user confirms
   each item**.
6. Each confirmed fix is propagated: the whole deck is searched for other
   cards carrying the same fact, so one correction fixes every copy.

## Requirements

- Anki with the [AnkiConnect](https://ankiweb.net/shared/info/2055492159)
  add-on (default endpoint `http://127.0.0.1:8765`)
- An AI agent that supports `SKILL.md`-style skills (Claude Code, Muse,
  and similar), with web access for source verification

## Install

Copy this folder into your agent's skills directory, e.g.:

```sh
git clone https://github.com/quizk55555-oss/anki-deck-factcheck
cp -r anki-deck-factcheck ~/.claude/skills/
```

## Usage

Ask your agent something like:

- "Fact-check the next batch of my Anki deck `Quiz`."
- "Continue the deck fact-check from the progress file."

The agent will check one batch, present confirmed errors and
needs-judgement items separately, and stop for your confirmation before
changing any card.

## 日本語

Anki の大きなデッキを、**古い順に固定バッチで事実確認し、間違ったカードを
絶対に書き換えない**ためのエージェントスキルです。

7万枚超のクイズデッキを実際に確認する中で繰り返し起きた2つの失敗が元に
なっています。チェック役が報告するノートIDは1つずれたり隣のノートを指したり
することが多く、そのまま適用すると正しいカードを書き換えてしまうこと。
そして、250枚以上を一度に渡すとレポートが途中で切れてしまうこと。

そのためこのスキルでは、①125枚ごとのスライスで確認する、②報告されたIDは
必ず実物のノートと突き合わせてから提案する、③事実は一次情報源で裏を取る、
④修正はユーザーが項目ごとに承認してからだけ適用する、⑤確定した修正は
デッキ全体に同じ事実を持つカードへ伝播させる、をルール化しています。

## License

MIT — see [LICENSE](LICENSE).
