# Contributing

Thanks for taking the time to improve markitdown-docker.

## How contributions work

This repository does not accept pull requests from outside; opening one is limited to
the maintainer. There is not enough time to review them. Contributions come in through
issues instead:

1. **Open an issue** from the templates: a bug report or a feature request. A security issue
   does not belong there — see [SECURITY.md](SECURITY.md). A useful bug report has the image
   tag you ran, the exact command, and the summary line or log you got. A small file that
   reproduces it helps — do not attach a confidential document. A file that converts into
   wrong or poor Markdown is an upstream problem; report it to
   [microsoft/markitdown](https://github.com/microsoft/markitdown).
2. **Propose a fix, if you have one.** Describe it in the issue, or link a commit or
   branch in your fork. A linked fork is read as a reference only: it is never merged or
   cherry-picked. The maintainer writes the change.
3. **The maintainer opens the pull request** if the issue is taken up, links it to the
   issue, and credits whoever supplied the analysis or fix that went in — the reporter or
   someone who commented — with a `Co-authored-by:` trailer on the commit, using their
   GitHub noreply address. Proposals that were not adopted are not credited.

Not every issue is taken up, and a fix may go in differently from the one proposed.

## Trying a fix in your fork

This repository is a Docker image around Microsoft's
[markitdown](https://github.com/microsoft/markitdown). `docker/Dockerfile` installs the pinned
dependencies and `docker/markitdown/convert.py` — one file — is the whole driver: it reads the
files directly under `/data/input`, converts every supported one, writes `<stem>.md` into
`/data/output`, and prints a summary. The tests live in `docker/markitdown/tests/` and run with
pytest inside the container.

You do **not** need Python locally. Docker, the Docker Compose plugin and GNU Make are enough.

```bash
make build     # build the image from compose.yaml
make test      # run pytest inside the container
make convert   # convert whatever is in data/input into data/output
make clean     # remove the generated *.md from data/output
```

`compose.yaml` is the development definition: it builds the image locally and bind-mounts
`./docker/markitdown` onto `/app`, so `make test` and `make convert` run against your working
tree. The image published to GHCR does not carry that mount — `convert.py` is baked into it at
build time — so the bind mount only ever affects a local build, never the distributed image.

Before you link a fix from an issue, `make build` and `make test` should pass. Say in the issue
which commands you ran and what they printed.

## Before you change code

1. `convert.py` stays a single file with no dependency beyond `markitdown` and the standard
   library. It is the only thing this project ships on top of upstream; a driver that needs its
   own library is a sign the change belongs upstream instead.
2. A batch must never be stopped by one bad file. Conversion errors are collected and reported in
   the summary; unsupported extensions are skipped. Keep both behaviors, and cover any change to
   them in `docker/markitdown/tests/`.
3. Bugs and missing formats in the conversion itself belong to
   [microsoft/markitdown](https://github.com/microsoft/markitdown), not here. This repository only
   packages it. `SUPPORTED_EXTENSIONS` in `convert.py` may be extended once upstream supports the
   format and the extra is added to `requirements.in`.
4. Think twice before adding a dependency. Every one of them lands in the distributed image and
   grows both its size and its license surface — everything shipped today is permissive
   (MIT / BSD / Apache-2.0 and similar), and that must stay true. `requirements.txt` is generated,
   so edit `requirements.in` and regenerate it with
   `uv pip compile requirements.in -o requirements.txt`.
5. The image runs as a non-root user, uid/gid 1000 — chosen because it matches the default first
   user on most Linux desktops, so a bind-mounted `data/output` is writable without extra setup.
   Keep `USER` as the last instruction in the Dockerfile; anything that needs root goes above it.

## Use of AI

AI assistance is fine. Submitting what an AI produced without understanding it is not.

Generating a submission takes seconds; verifying one takes a person's time. Sending
unverified output moves that cost onto the maintainer and takes time away from the work
this project actually needs.

Before you open an issue or propose a fix, you are expected to have read the output,
verified it against this repository, and be able to explain and defend it. You are the
author of what you submit, whatever tool helped you write it.

Issues that appear to be unreviewed AI output — invented inputs that do not exist, a
proposed fix that does not follow from the description, boilerplate that does not engage
with this project — are **closed without notice and without individual explanation**. That
judgment is the maintainer's, and there is no appeal process; you are welcome to open a new
issue that shows your own reasoning.

Closing one does not mean the underlying point was worthless. If a closed issue contains
something useful, the maintainer may take it up as an issue raised by the maintainer,
without notice and without credit to the original submitter; the credit described in
[How contributions work](#how-contributions-work) applies to issues that are taken up, not
to ones closed under this section. Anything you submit, including a fix you describe or
link to, is licensed under the [MIT License](LICENSE), and opening an issue here means you
accept this handling.

## Maintainer notes

- `main` is protected; branch off and open a pull request. Commits must be signed.
- CI runs on every pull request: `ci.yml` (`test`, which is `make build` and `make test`) and
  `security.yml` (`hidden-content`, `secrets`, `sca`, `workflow-audit`, `actionlint`). All of
  them must pass.
- Pin any GitHub Action to a full commit SHA with a `# vX.Y.Z` comment, and pin Docker images
  by digest. Renovate keeps those pins current.
- Commit messages use a `feat:` / `fix:` / `docs:` / `chore:` / `ci:` prefix.
- Release notes are generated from pull request labels per `.github/release.yaml`
  (`Impact: Breaking`, `Kind: Feature`, `Kind: Enhancement`, `Kind: Bug Fix`,
  `Kind: Dependencies`; `Meta: Release note ignored` to leave one out).

### Releases

Creating a tag is blocked by the `protect-tags` ruleset and `GITHUB_TOKEN` cannot bypass it, so
the maintainer always pushes the tag from a local clone.

1. Update `main`, then create and push a signed tag.

   ```bash
   git tag -s vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   ```

2. `release.yml` builds the image for `linux/amd64` and `linux/arm64`, pushes it to GHCR with
   provenance and SBOM attestations, and creates the GitHub Release with notes generated from the
   labels of the pull requests included (a tag containing a `-` is published as a prerelease).
3. **First release only**: a package pushed to GHCR is created private. Switch it to Public by
   hand in the package settings, otherwise `docker run` fails for everyone else.
4. Update the image tag in the three places it is pinned:
   - `README.md`
   - `README.ja.md`
   - `.github/ISSUE_TEMPLATE/bug_report.yml` (the placeholder)

No `latest` tag is published. `vX.Y.Z` and `X.Y.Z` are never moved once pushed; `X.Y` follows the
latest patch release.

By contributing you agree that your contributions are licensed under the
[MIT License](LICENSE). Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).
