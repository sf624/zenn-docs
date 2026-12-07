# zenn-docs

Japanese technical articles published on Zenn (`articles/*.md`).

## Git

- No pull request is needed in this repository (since December 2026): when asked to commit or publish, commit on `main` and push it directly.
- Commit messages stay in English.
- If a pull request is opened anyway, write its title and description in Japanese.

## Articles

- `published: true` in the front matter marks an article as published. The others are drafts.
- Zenn renders `$$ … $$` blocks with KaTeX. Draw proof figures as nested `\dfrac` trees (KaTeX has no bussproofs), not as text art in a code block: `⇒` and `∨` are double width in some readers' fonts, and the tree breaks.
- To check how an article renders: `npx zenn preview --port N --no-watch`, then headless Chrome through `~/.claude/skills/webgl-capture/scripts/chrome.mjs`. WSL has no Japanese font: give Chrome a `FONTCONFIG_FILE` whose fonts.conf includes `/etc/fonts/fonts.conf` and adds `<dir>/mnt/c/Windows/Fonts</dir>`. The text column is about 700px wide on a desktop.
