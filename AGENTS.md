# AGENTS.md

## Repo Shape
- Minimal Jekyll 4 GitHub Pages site, not the old Academic Pages template.
- Public pages are `_pages/about.md`, `_pages/research/cake.md`, and `_pages/404.md`; `_config.yml` includes `_pages` and `files`.
- Page-specific markup lives in `_pages/*.md`; most custom visual styling lives inline in `_includes/head/custom.html`, with `assets/css/main.scss` only importing Font Awesome.
- `assets/js/site.js` only handles research abstract toggles and clickable paper cards. Do not reintroduce `main.min.js`, jQuery, Plotly, MathJax, Mermaid, or an npm pipeline unless explicitly requested.

## Commands
- On this macOS/Apple Silicon setup, use Homebrew Ruby before Bundler commands if `jekyll` is not found:
  `export PATH="/opt/homebrew/opt/ruby/bin:$PATH" && export GEM_HOME="$HOME/.gem/ruby/4.0.0" && export PATH="$GEM_HOME/bin:$PATH"`
- Install deps: `bundle install`
- Local server: `bundle exec jekyll serve -l -H localhost`
- Production check: `bundle exec jekyll build`
- No repo lint, typecheck, test, CI workflow, or package manager scripts are configured; a successful Jekyll build is the focused verification step.
- Restart the dev server after changing `_config.yml`.

## Workflow
- `master` is the GitHub Pages production branch. Use `feat/*` branches for changes, then merge to `master` only when ready to publish.
- `Gemfile.lock` exists locally but is ignored, as are `_site/`, `.jekyll-cache/`, `.bundle/`, `/vendor/`, `CLAUDE.md`, and `.claude/`; do not commit these unless the workflow intentionally changes.
- Keep asset additions tied to live pages: profile/favicon files, public PDFs in `files/`, and CAKE research assets under `files/research/cake/` and `images/research/cake/`.

## Visual Direction
- Clean, simple, and elegant single-column layout with a restrained editorial, slightly retro feel.
- Use only black, neutral gray, and white: `#0a0a0a`, `#171717`, `#404040`, `#666666`, `#cfcfcf`, `#ffffff`. No colored accents.
- Use one typeface, `Geist`, for headings and body text.
- Use generous spacing, square or 2px corners, hairline rules, outlined buttons, small letter-spaced uppercase labels, and gentle transitions. Avoid pills, large radii, and soft gray fills.
- Avoid reintroducing colored accents or generic academic template styling.

## Existing Instructions
- Root `CLAUDE.md` is ignored local guidance and contains stale references to collections and template pages. Trust this file, `README.md`, `Gemfile`, and `_config.yml` over `CLAUDE.md` when they disagree.
