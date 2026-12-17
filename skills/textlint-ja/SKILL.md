---
name: textlint-ja
description: Use this skill to proofread Japanese prose in Markdown files with textlint (spacing between half-width and full-width characters, spacing around code and emphasis, Japanese punctuation, hiragana for formal nouns, auxiliary verbs, adverbs and conjunctions, and ja-technical-writing style checks), for example before committing or opening a PR. Also use it to set up textlint in a project when the user asks. A default config is bundled in this skill's `config/` directory, so it works in projects without their own textlint setup.
---

# textlint-ja

This skill covers two use cases:

- run textlint on the specified files, with the project's own textlint setup or with the config bundled in this skill
- set up textlint in the current project, only when the user asks for it

## Run textlint

### Choose the command

1. If the target project has its own textlint config (`.textlintrc`, `.textlintrc.{json,yaml,yml,js,cjs}`, or a `textlint` key in `package.json`) and installs textlint, use them as is:

   ```sh
   npx textlint <files>
   ```

   If that config does not enable `ja-hiragana-keishikimeishi`, `ja-hiragana-hojodoushi` and `ja-hiragana-fukushi`, it reports no hiragana problems at all. Tell the user, and also run a hiragana-only config that you [generate from the bundled config](#generate-a-subset-of-the-bundled-config). It holds only the hiragana rules, so it does not override the project's other conventions such as punctuation.

2. Otherwise, use the config bundled with this skill, `${CLAUDE_SKILL_DIR}/config/.textlintrc.yaml`. Pass every rule package to `npx`, because a plain `npx textlint` cannot resolve rules that the project does not install:

   ```sh
   npx -y \
     -p textlint \
     -p textlint-filter-rule-allowlist \
     -p textlint-filter-rule-comments \
     -p textlint-rule-ja-hiragana-fukushi \
     -p textlint-rule-ja-hiragana-hojodoushi \
     -p textlint-rule-ja-hiragana-keishikimeishi \
     -p textlint-rule-ja-no-space-around-parentheses \
     -p textlint-rule-ja-no-space-between-full-width \
     -p textlint-rule-ja-space-around-code \
     -p textlint-rule-ja-space-around-emphasis \
     -p textlint-rule-ja-space-around-strong \
     -p textlint-rule-ja-space-between-half-and-full-width \
     -p textlint-rule-preset-ja-technical-writing \
     -p textlint-rule-prh \
     textlint --config "${CLAUDE_SKILL_DIR}/config/.textlintrc.yaml" <files>
   ```

The bundled `.textlintrc.yaml` rewrites `、` and `。` to `，` and `．`. Before you run it with `--fix`, check the punctuation of the target files. If they use `、` and `。`, run a config without the punctuation dictionary that you [generate from the bundled config](#generate-a-subset-of-the-bundled-config), so that `--fix` does not rewrite every sentence.

`${CLAUDE_SKILL_DIR}` is the directory that contains this `SKILL.md`. If your agent does not expand the variable, resolve `config/` relative to this file instead.

`npx` caches the packages under `~/.npm/_npx`, so only the first run downloads them.

### Generate a subset of the bundled config

When only part of the bundled config applies, generate a config from `${CLAUDE_SKILL_DIR}/config/.textlintrc.yaml`. Do not edit the bundled file.

1. Copy `.textlintrc.yaml` to a temporary directory outside the target project, so that the project does not pick it up.
2. Remove the parts that do not apply:
   - Hiragana only: keep `filters`, and keep only `prh`, `ja-hiragana-keishikimeishi`, `ja-hiragana-hojodoushi` and `ja-hiragana-fukushi` in `rules`. Also remove `.textlint.prh-ja-punctuation.yaml` from `rulePaths` of `prh`.
   - Without punctuation: remove `.textlint.prh-ja-punctuation.yaml` from `rulePaths` of `prh`.
3. Make the dictionary paths absolute: `rulePaths` of `prh` and `rulePath` of `ja-hiragana-fukushi`. textlint resolves them relative to the config file, and the dictionaries stay in `${CLAUDE_SKILL_DIR}/config/`.
4. Run the command of step 2 with `--config` set to the generated file.

Do not copy the bundled config into the target project unless the user asks for it.

### Workflow

1. Run with `--fix` to apply the automatic fixes.
2. Review the changes with `git diff`. Automatic fixes can be wrong, so revert those by hand. Known cases:
   - `no-mix-dearu-desumasu` rewrites the style of a quotation.
   - A fix that changes the length of a word (`事` to `こと`) breaks the column alignment of a Markdown table. textlint does not format tables, so realign the changed rows.
3. Run the command once more without `--fix` and fix the remaining problems.

## Handle the results

- Fix each reported problem by rewriting the sentence, not by suppressing the rule.
- Use `<!-- textlint-disable -->` / `<!-- textlint-enable -->` only for text that must stay verbatim (quotations, code-like identifiers, and so on).
- For a document that mixes Japanese and English prose, run this skill first and then the `textlint-en` skill, each with its own config. The two configs do not know about each other, so review the `git diff` after both runs.

## Set up textlint for the project

Only when the user asks for it:

1. Install the packages as dev dependencies:

   ```sh
   npm install --save-dev \
     textlint \
     textlint-filter-rule-allowlist \
     textlint-filter-rule-comments \
     textlint-rule-ja-hiragana-fukushi \
     textlint-rule-ja-hiragana-hojodoushi \
     textlint-rule-ja-hiragana-keishikimeishi \
     textlint-rule-ja-no-space-around-parentheses \
     textlint-rule-ja-no-space-between-full-width \
     textlint-rule-ja-space-around-code \
     textlint-rule-ja-space-around-emphasis \
     textlint-rule-ja-space-around-strong \
     textlint-rule-ja-space-between-half-and-full-width \
     textlint-rule-preset-ja-technical-writing \
     textlint-rule-prh
   ```

   Use the project's package manager (`pnpm`, `yarn`, and so on) when it does not use `npm`.

2. Copy `config/.textlintrc.yaml`, `config/.textlint.prh-ja-punctuation.yaml`, `config/.textlint.prh-ja-hiragana.yaml` and `config/.textlint.ja-hiragana-fukushi.yml` to the project root. The last one is the dictionary of `ja-hiragana-fukushi` without the entry `正しく` to `まさしく` and the entries of adverbs to write in kanji (`最も`, `更に`, `概ね`, and so on). The bundled config also keeps `上` in kanji with the `allowlist` filter, because `ja-hiragana-keishikimeishi` has no option to exclude it. If the project uses `、` and `。`, leave out `.textlint.prh-ja-punctuation.yaml` and its entry in `rulePaths`. If the project already has a textlint config, copy the dictionary files and merge the `filters` and `rules` entries of the bundled config into the existing config instead, and keep the project's setting where the two conflict.
3. Add the scripts to `package.json` (for example, for Markdown files):

   ```json
   {
     "scripts": {
       "lint:text": "textlint \"**/*.md\"",
       "lint:text:fix": "textlint --fix \"**/*.md\""
     }
   }
   ```

4. If the project runs `textlint --fix` in a Git hook (lint-staged, pre-commit, and so on), the wrong fixes listed in [Workflow](#workflow) step 2 are committed without review. Tell the user, and suggest running textlint without `--fix` in the hook.
