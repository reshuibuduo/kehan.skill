# kehan.skill

**English** | [简体中文](README.zh-CN.md)

`kehan.skill` is an invokable Agent Skill (`$dong-kehan`, `SKILL.md` v0.2.0) that packages reasoning moves, judgment heuristics, and structured writing procedures extracted from a bounded Chinese article corpus. When loaded into a compatible host, it applies those patterns to project discussions, Q&A, essays, and README drafts, and switches to an offline lookup script when you ask for source citations or verbatim passages.

This repository is a corpus-bounded simulation built from a small sample (5 local full texts totaling 32,500 characters across a 40-record catalog). It does not fine-tune or modify model weights, does not represent the original author's real-time views or investment decisions, and is not an official project. Both `SKILL.md` and the underlying article corpus are written in Chinese.

```mermaid
flowchart LR
  U["Prompt ($dong-kehan)"] --> S["dong-kehan/SKILL.md"]
  S -->|"Discussion & writing"| W["voice.md · writing.md · casebook.md"]
  S -->|"Citation lookup"| L["scripts/library.py"]
  L --> D["articles.jsonl (40) & local texts (5)"]
```

At runtime, the host reads [`dong-kehan/SKILL.md`](dong-kehan/SKILL.md) for six decision moves, four candidate mental models, and explicit scope boundaries, pulling `voice.md`, `writing.md`, or `casebook.md` only when a task needs voice calibration, long-form structure, or in-corpus cases. Factual citation queries stay separate from normal discussion so responses do not turn into retrieval reports by default.

## Install & Package

Install directly with the [`skills` CLI](https://github.com/vercel-labs/skills#install-a-skill) (requires Node.js 22.20+):

```bash
npx skills add reshuibuduo/kehan.skill --skill dong-kehan
```

Select your target host when prompted, or pass `-g` for a global install, then invoke `$dong-kehan` in a new session. To inspect the materials locally or build the archive yourself, clone the repository and run the deterministic packager (Python 3.9+, standard library only):

```bash
git clone https://github.com/reshuibuduo/kehan.skill.git
cd kehan.skill
python3 scripts/package_skill.py --output dist/kehan.skill
```

Pre-built `.skill` archives (standard ZIP files rooted at `dong-kehan/`) are published on [GitHub Releases](https://github.com/reshuibuduo/kehan.skill/releases/latest), with release checksums recorded in [`SHA256SUMS`](SHA256SUMS).

## Usage

After loading the skill in your host, invoke `$dong-kehan` on a concrete decision or drafting task rather than asking abstract style questions. Because the skill instructions and corpus are in Chinese, Chinese prompts work most directly; equivalent prompts in English follow the same structure.

**Discussion / Q&A** — press for a concrete trade-off, a checkable next step, and explicit conditions that would change the advice:

```text
Use $dong-kehan to discuss this with me: I built an AI memory prototype and met
several researchers, but have made little progress in three months. Should I shore
up fundamentals, seek collaborators, or keep iterating on the product? Give a
current judgment from these facts, one checkable step for the next two weeks, and
what evidence would change your mind. Do not speak on behalf of the original author.
```

**Writing** — specify the belief you want to shift and restrict the model to facts you provide:

```text
Use $dong-kehan's article workflow to draft "Why Knowing Strong People Still Hasn't
Made Me Stronger". State which assumption the piece shifts, unpack the mechanism,
include one serious counterexample, and close with concrete reader actions. Use
only the facts I supply; do not invent personal stories, quotes, or statistics.
```

**Source lookup** — ask directly for an article title, citation, or original wording to enter reference mode via `scripts/library.py`. Synthetic sample runs and an earlier skill-drafted README workflow are kept in [`examples/conversation.md`](examples/conversation.md) and [`examples/README-generation.md`](examples/README-generation.md).

## Offline Corpus CLI & Data Boundaries

You can inspect and verify the catalog without calling any model. `dong-kehan/scripts/library.py` uses only the Python 3.9+ standard library, runs fully offline, and performs no network requests or background jobs. Runtime model execution, web access, and billing during `$dong-kehan` chats remain governed by your host client.

```bash
python3 dong-kehan/scripts/library.py validate
python3 dong-kehan/scripts/library.py stats
python3 dong-kehan/scripts/library.py search '成长 作品' --scope usable --limit 3
python3 dong-kehan/scripts/library.py text dkh-user-20261110-07 --offset 0 --length 2000
```

You can also inspect individual metadata entries with `show <id>`. Running `stats` reports `total: 40`, `local_full_text_count: 5`, and `full_history_verified: false`.

The 40 catalog records break down into 6 verified-byline entries (`verified_self`), 4 user-supplied text records (`user_supplied`), 2 official supplements (`official_supplement`), 4 entries attributed to other authors (`verified_other`), and 24 unresolved leads (`unresolved`). The 5 locally stored full texts (32,500 characters total) include a user-supplied body attached to one existing `verified_self` financing record (`dkh-4744893`), not 5 additional verified articles on top of the 6. That financing text has signed-reprint evidence but has not been diffed word-for-word against the original WeChat page, and the remaining 4 local texts lack independently verified bylines, original titles, or publication dates.

Retrieval scopes keep these provenance boundaries intact: `usable` (default) searches `verified_self` plus `user_supplied`; `self` restricts results to verified bylines; `supplied` searches only the 5 saved full texts; and `other`, `supplement`, `pending`, and `all` expose the remaining partitions when explicitly requested. All 8 voice excerpts, 6 case cards, and 4 candidate mental models come from this same bounded corpus, so their counts do not add up to more independent evidence. Narrative cases are in-corpus accounts rather than verified biography, multi-speaker transcripts keep student, teacher, and narrator statements separate, and stronger primary sources may overturn current abstractions.

## Repository Layout

```text
kehan.skill/
├── dong-kehan/                   # Self-contained skill package
│   ├── SKILL.md                  # Entry instructions, 6 moves, 4 candidate models
│   ├── FIDELITY.md               # Evaluation summary and known limitations
│   ├── agents/openai.yaml        # Host display metadata
│   ├── scripts/library.py        # Offline retrieval, integrity, and stats CLI
│   └── references/               # voice.md, writing.md, casebook.md, articles.jsonl,
│                                 # coverage.json, collection.md, research/, user-provided/
├── evaluations/                  # Blind comparison answers, review, and method.json
├── examples/                     # Synthetic Q&A output and README generation notes
├── scripts/package_skill.py      # Deterministic .skill ZIP builder
└── tests/                        # 40 unit tests for retrieval, assets, and packaging
```

## Verification & Evaluation

Run the automated test suite from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

All 40 tests pass, checking schema validity, SHA-256 hashes of the 5 local texts, exact character spans for the 8 voice excerpts, symlink/path safety, and deterministic `.skill` packaging. Passing code and asset tests verifies package integrity only; it does not prove that generated responses match a real person.

An independent blind review ([`evaluations/blind-review.md`](evaluations/blind-review.md), summarized in [`dong-kehan/FIDELITY.md`](dong-kehan/FIDELITY.md)) compared outputs with and without the skill across three tasks (Q&A, short essay, and unknown-stance boundary). The overall result was a **tie**: with-skill answers matched a few sample-specific concepts more closely, which is not enough to claim a reliable capability gain. Because all 5 full texts were read during extraction and no unseen held-out corpus has been tested, this repository reports no fidelity percentage.

## Method & License

This skill adapts ideas from [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) (MIT license preserved in [`dong-kehan/references/NUWA-LICENSE.txt`](dong-kehan/references/NUWA-LICENSE.txt)) into a corpus-bounded variant; it is not an official Nuwa release and does not claim complete six-track research.

The [MIT License](LICENSE) covers only original scripts, prompts, tests, and self-written documentation in this repository. Third-party articles, verbatim excerpts in `dong-kehan/references/user-provided/` and `voice.md`, and other external materials are not relicensed under MIT and remain under their original rights; see [`NOTICE.md`](NOTICE.md) for details.
