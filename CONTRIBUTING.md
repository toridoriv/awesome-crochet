# Contribution Guidelines

Please note that this project is released with a [Contributor Code of Conduct](code-of-conduct.md). By participating in this project you agree to abide by its terms.

---

Ensure your pull request adheres to the following guidelines:

- Make sure you take care of this
- And this as well
- And don't forget to check this

Thank you for your suggestions!

## Commit Message Format

This project follows the [Gitmoji](https://gitmoji.dev/) convention for commit messages, with optional scopes for extra context. Format your commit messages as:

```tcl
<gitmoji> [(scope):] <imperative description>
```

### Common Gitmojis for This Project

- ✨ (`:sparkles:`): Add a new crochet resource, pattern site, or category.
- 📝 (`:memo:`): Update or improve descriptions, links, or documentation.
- 🎨 (`:art:`): Improve the structure, formatting, or symbol tags of the list.
- 🩹 (`:adhesive_bandage:`): Fix a typo, broken link, or inaccurate symbol tag.
- 🔥 (`:fire:`): Remove a dead link or outdated resource.
- 🧑‍💻 (`:technologist:`): Improve developer experience, tooling, or editor configurations.

### Recommended Scopes

Scopes are optional, but encouraged when a change targets a specific section or maintenance area:

- **`patterns`** — Changes to the `Patterns` section.
- **`misc`** — Changes to the `Miscellaneous` section.
- **`symbols`** — Updates to the symbol legend or resource platform/pricing tags (`🌐`, `🆓`, `💰`, etc.).
- **`lint`** — Tooling, linters, or formatting configurations (e.g., Prettier, `awesome-lint`).
- **`ci`** — GitHub Actions or automated link-checking workflows.

### Examples

- ✨ (patterns): Add Ravelry
- 🩹 (misc): Fix broken URL for Yarnspirations
- 🎨 (symbols): Add missing platform and pricing symbols to Ribblr
- 🔥 Remove discontinued crochet pattern archive
- 🧑‍💻 (lint): Format Markdown files with Prettier when editing in VSCode
- 🎨 Format with Prettier

## Updating your PR

A lot of times, making a PR adhere to the standards above can be difficult. If the maintainers notice anything that we'd like changed, we'll ask you to edit your PR before we merge it. There's no need to open a new PR, just edit the existing one. If you're not sure how to do that, [here is a guide](https://github.com/RichardLitt/knowledge/blob/master/github/amending-a-commit-guide.md) on the different ways you can update your PR so that we can merge it.
