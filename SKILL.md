---
name: open-source-readme
description: "Redraft READMEs so they read like a serious shipped project."
version: 1.0.0
author: marionliew
license: MIT
platforms: [macos, linux, windows]
metadata:
  hermes:
    tags: [readme, docs, open-source, packaging, writing]
    category: productivity
    related_skills: [humanizer, html-design]
---

# Open-Source README / Project Packaging

Most agents write READMEs the same AI way: a docstring intro ("X is a tool for..."), a wall of emoji headers, a boilerplate "features" list in threes, and a generic Contributing/License tail. That reads as low-effort filler no matter how correct the content. This skill is the standard for making a project look like someone ships it for real.

Apply it whenever the user asks to write or redraft a README, or says one looks low / AI-flavored / badly packaged. Run humanizer's de-AI pass on the prose afterward; this skill governs structure, tone, and the "ships-for-real" signals.

## 1. Before writing: extract the real hook

Do not start from a template. First answer these, concretely:

- What does it do in one plain sentence my mom understands, then in one sentence a practitioner respects?
- What is the single job it does better than the obvious alternative (Anki? a script? a lib?)
- Who is it for, and one situation where it clearly wins?
- What is it explicitly not (scope boundary)?

Write the title + one-line hook from that, not a generic intro.

## 2. The first screen is everything

The fold (title .. paragraph under the badges) decides whether anyone reads on. It must contain:

- A sharp one-liner hook, not "A ... tool".
- What it looks like in action within ~15 lines: a terminal block, a tiny ASCII flow, or one concrete code/command block. Show, don't say.
- No purpose-duck intro. Delete "This project aims to provide...", "It is designed to...". State the job.

## 3. Structure a serious OSS README

The order that reads as deliberate:

1. Title + one-liner + badges (license, version, maybe CI). Real shields.io or GitHub-action badges; skip the decorative emoji row.
2. The idea / why it exists - 1-3 short paras from the hook, with a tiny plain diagram or flow if it helps. ASCII/art beats a stock diagram.
3. Install - the exact commands. Someone copies and it works.
4. Quick start / usage - concrete, copy-pasteable.
5. How it works - short; architecture only if it earns its place (a couple of bullets or one compact table), never a wall of layer fluff.
6. Scope box - explicitly what it does NOT do (kills the "is it Y too?" question and reads as confident).
7. Configuration / extension if real.
8. Honest limitations / non-goals (short, no hedging walls).
9. Tests - one line + how to run.
10. Contributing / License - 1-2 lines; real projects keep this terse.

Skip anything that doesn't earn its place. A serious README is short where it can be.

## 4. Tone: confident, specific, plain

- Active voice, present tense. Avoid passive stacks.
- Specific beats vague. "Anki remembers, this teaches" beats "spaced-repetition enhancement platform". "3 files, 200 lines" beats "minimal".
- No emoji headers, no emoji bullet decoration.
- No boldface soup. Bold one thing per line max.
- One claim per sentence. Cut "not only... but also", "moreover", "additionally".
- Avoid AI vocabulary: harness, leverage, empower, seamlessly, robust, intuitive, cutting-edge, delve, unlock, foster. Prefer concrete verbs: opens, runs, returns, writes.
- Non-goals stated plainly are a confidence signal, not a weakness.

## 5. Anti-AI-slop checklist (run before shipping)

Read the draft cold and delete each match:

- [ ] "X is a tool/platform/framework/enhancement for..." generic opener
- [ ] Emojis in headings or bullets
- [ ] Rule-of-three feature lists
- [ ] "It's not just A, it's B" negative parallelisms
- [ ] "Whether you're a beginner or a seasoned pro" cliches
- [ ] "This project aims to provide / is designed to"
- [ ] "Robust / intuitive / seamless / harness / leverage / unlock"
- [ ] Boldfaced inline headers like "**User Experience:** ..."
- [ ] Generic tail sections with no content ("Conclusion", "Future plans" as padding)
- [ ] Curly quotes instead of straight quotes
- [ ] Knowledge-cutoff hedges ("as of now...")
- [ ] Empty upbeat closing ("the future is bright")
- [ ] Title-case every-word headings (use sentence case)
- [ ] Padding that restates the heading in the first sentence under it

## 6. "One-line install" - shell vs agent prompt

Clarify which kind the user means before building it:

- A bash one-liner (`curl ... | bash`) - a shell installer. Has uninstall/guard concerns.
- A one-line AI-agent prompt ("paste this into your assistant") - a self-contained instruction the agent runs end-to-end: clone, create dirs, install deps, verify. This is the modern "just paste into your assistant" install.

Both are legitimate; they are different artifacts. If the user says "提示词" (prompt), they mean the agent prompt, not shell. A good agent-prompt installer is: one paragraph, names the repo/URL, lists the steps and target dir, states the verification command and what "done" looks like, and flags non-goals (don't touch my existing files/secrets).

Keep the agent prompt short enough to paste into a chat box, and test that the steps it names actually work.

## 7. Language / bilingual choice

For a personal project that may go public: write the primary README in the audience's language (global OSS -> English). If the primary audience is Chinese, a sharp Chinese README beats a forced/stiff English one - stiff English reads more "AI" than honest Chinese.

**When the user asks for a language toggle (中英文切换标签):** the standard pattern is a small centered language bar right under the H1, bold on the current language, linking to the other:

```html
# AnkiTutor

<p align="center">
  <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>
```

The other file flips it: `<a href="README.md">English</a> · <b>简体中文</b>`. This is the convention on many well-known OSS repos. Two requirements: (1) the language bar is the FIRST thing under the H1, before any prose; (2) the two files are true mirrors - same structure and content, translated, not one a summary of the other. Do not add a toggle unless the user asks; a single primary-language README is often the sharper choice.

## 8. Errors I've made (don't repeat)

- Writing "one-line install" as a bash script when the user meant an agent prompt. Ask or infer from "提示词".
- Emoji/decorative badges row to look "modern". Serious projects don't need it.
- Padding the docs/ folder with an engineering-spec.md that just restates the README. Either unique value or omit.
- Assuming a "Features" section is required. A good README shows behavior; "features" lists are for sales pages.

Keep this standard tight. The point is a README that reads like it was written by the person who built the project and uses it daily - not by an LLM running a checklist.
