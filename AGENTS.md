# Résumé

Source content and build scripts for Kieran's curriculum vitae (CV), compiled
from LaTeX to PDF, and converted to Word (.docx). Releases are tagged in Git and
built automatically by CI.

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Tech stack

- **LaTeX** (`pdflatex`), from [**TinyTeX**](https://yihui.org/tinytex/), which
  in turn is installed by [**mise**](https://mise.jdx.dev) and pinned in
  `mise.toml`. LaTeX packages come from the frozen TeX Live 2022 archive, so
  the build is reproducible and consistent across environments, eg. in the
  devcontainer and delivery pipeline.

- [**Pandoc**](https://pandoc.org), also pinned in `mise.toml`, to convert the
  same LaTeX source to Word.

- **GitHub Actions**, to build the PDF and attach it to GitHub releases on tag
  push. The Word version is built locally only, not in CI.

## Project structure

- **[src/kieran-potts-cv.tex](./src/kieran-potts-cv.tex)** — The CV source,
  compiled by `pdflatex`.

- **[src/docx/](./src/docx)** — The Word build's inputs: `macros.tex` defines
  Pandoc-friendly replacements for the CV's macros); `filter.lua` maps the
  document onto Word styles; and `reference.docx` defines the styles and page
  setup.

- **[mise.toml](./mise.toml)** — Pins TinyTeX and Pandoc.

- **[run/](./run/)** — Install and build scripts. `install` installs TinyTeX,
  Pandoc, and the LaTeX packages the CV uses. `build` runs `pdflatex` (via
  `mise exec`), and `build-docx` runs Pandoc, both outputting to `dist/`. CI
  runs `install` and `build`, but not `build-docx`.

- **[dist/](./dist)** — Build output. Not committed.

- **[CHANGELOG.md](./CHANGELOG.md)** — Per-release notes, aligned with Git tags.

## Tools

- **`make install`** — Install the LaTeX toolchain. Run it once on a new machine
  or devcontainer, and again after `mise.toml` or the package list in
  `run/install` changes.

- **`make build`** — Compile `src/kieran-potts-cv.tex` to
  `dist/kieran-potts-cv.pdf`. It stops at the first LaTeX error, rather than
  prompting, so it runs unattended.

- **`make build-docx`** — Convert the same source to
  `dist/kieran-potts-cv.docx`.

- **`make version`** — Tag a release point. Interactive. Moves the
  `CHANGELOG.md` "Unreleased" entries under the new version, commits, and
  creates an annotated tag, without pushing.

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- MUST run `chmod +x run/*` after cloning, since the scripts are not
  executable by default on all systems.

- RECOMMENDED to tag releases as `v[major].[minor].[patch]` with an annotated
  tag (`git tag -a`), including a summary of changes in the tag message, and
  push with `git push --follow-tags`. CI creates the GitHub release and
  attaches the compiled PDF automatically. The Word version is not released.

- SHOULD run `make build-docx` and check the Word version after changing the
  structure or macros of `src/kieran-potts-cv.tex`, since Pandoc parses only a
  subset of LaTeX. New custom commands in the CV source file MAY need a
  counterpart in `src/docx/macros.tex`. Optional arguments MUST stay on the
  same line as their command, eg. `\resumeSubheading[0pt]`, else Pandoc
  misreads them, breaking the Word build.

- Release notes SHOULD be formatted using Markdown, consistent with
  `CHANGELOG.md`.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as-and-when required for the task at hand.

- [**TS-10: Releasing**](https://kieranpotts.com/standards/010/AGENTS.md)
- [**TS-11: Versioning**](https://kieranpotts.com/standards/011/AGENTS.md)
- [**TS-60: GitHub Actions**](https://kieranpotts.com/standards/060/AGENTS.md)
