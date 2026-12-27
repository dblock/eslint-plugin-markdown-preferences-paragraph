# Changelog

## 0.3.1 (Next)

- [#23](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/23): Upgrade `eslint-plugin-markdown-preferences` to 0.44.0 and drop its `@eslint/markdown` override - [@dblock](https://github.com/dblock).
- [#24](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/24): Upgrade `eslint-plugin-prose-spellcheck` to 0.2.0 and drop its `@eslint/markdown` override - [@dblock](https://github.com/dblock).
- [#27](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/27): Allow `string-width` 9, which fixes emoji, Indic, Thai, Lao, and Hangul cluster widths, alongside 8 - [@dblock](https://github.com/dblock).
- [#29](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/29): Pin GitHub Actions to commit SHAs, and have Dependabot update npm-package-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
- Your contribution here.

## 0.3.0 (2026/11/26)

- [#18](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/18): Fix empty archive overrides during next-version validation and retain hidden release recovery artifacts - [@dblock](https://github.com/dblock).
- [#19](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/19): Replace custom release automation with npm-package-release and its reusable workflow, preserving changelog, README pins, and exact-archive consumer validation - [@dblock](https://github.com/dblock).
- [#20](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/20): Upgrade npm-package-release and its reusable workflow to 0.2.0 - [@dblock](https://github.com/dblock).
- [#21](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/21): Support `@eslint/markdown` 9 alongside 8, develop against 9, and test both majors in CI - [@dblock](https://github.com/dblock).
- [#22](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/22): Use a synthetic changelog in the release simulation test so release preparation can run it - [@dblock](https://github.com/dblock).

## 0.2.0 (2026/11/08)

- [#12](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/12): Replace custom documentation spelling with eslint-plugin-prose-spellcheck 0.1.0 - [@dblock](https://github.com/dblock).
- [#13](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/13): Document trusted publishing for manually dispatched npm releases - [@dblock](https://github.com/dblock).
- [#14](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/14): Add opt-in, report-only paragraph/max-words - [@dblock](https://github.com/dblock).
- [#15](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/15): Upgrade eslint-plugin-prose-spellcheck to 0.1.1 - [@dblock](https://github.com/dblock).
- [#16](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/16): Add opt-in balanced numeric paragraph wrapping while retaining greedy defaults and conservative fix safety - [@dblock](https://github.com/dblock).
- [#17](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/17): Confirm npm registry publication after next-version preparation and tolerate visibility timeouts - [@dblock](https://github.com/dblock).

## 0.1.0 (2026/11/08)

- [#2](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/2): Add opt-in numeric paragraph wrapping and unwrapping, leaving paragraphs untouched when width is omitted, with data-driven file-fixture, packaged ESLint, and workflow-checker CLI tests - [@dblock](https://github.com/dblock).
- [#3](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/3): Reflow safe paragraphs to numeric widths even when existing lines fit, preserving hard breaks, literals, containers, and canonical wrapping; reset the unpublished version to 0.1.0 - [@dblock](https://github.com/dblock).
- [#4](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/4): Replace Markdownlint tooling with ESLint Markdown/style checks, this plugin's single-line paragraph rule, and native CSpell-backed spelling; add actual-configuration file fixtures and retain the reviewed vocabulary - [@dblock](https://github.com/dblock).
- [#5](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/5): Add an original editable pale blue paragraph-wrap logo, 160-pixel README placement, artwork maintenance guidance, and packaged-asset checks - [@dblock](https://github.com/dblock).
- [#7](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/7): Add manually dispatched release-it automation for version and changelog preparation, exact-artifact npm trusted publishing, tags and GitHub Releases, recovery artifacts, and the next development version - [@dblock](https://github.com/dblock).
- [#8](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/8): Prepare installation instructions for the first 0.1.0 release, simplify usage, separate configuration, fixing, and interoperability guidance, and update the README installation pin during releases - [@dblock](https://github.com/dblock).
- [#10](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/10): Rename the unpublished package and repository to eslint-plugin-markdown-preferences-paragraph, use the paragraph/paragraph-wrap namespace in examples and fixtures, and correct the staged npm bootstrap sequence - [@dblock](https://github.com/dblock).
- [#11](https://github.com/dblock/eslint-plugin-markdown-preferences-paragraph/pull/11): Rename the exported rule to wrap for paragraph/wrap configuration, including the project's own Markdown linting, documentation, and file fixtures before the first publication - [@dblock](https://github.com/dblock).
