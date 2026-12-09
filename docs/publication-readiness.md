# Reproduce and verify

## Reproduce the project

Run from a fresh checkout with the documented runtime and package manager:

```sh
bash scripts/setup.sh
pnpm --dir dashboard test
pnpm --dir rag test
EOS_E2E=1 pnpm --dir rag test
```

Follow the [demonstration guide](portable-portfolio.md). Note the source
revision, environment and command with each result. Retrieval filters are not
authorization. Use separate processes and indexes for separate trust domains.

## Build the documentation

Documentation tooling is separate from the application runtime:

```sh
python3 -m venv .venv-docs
.venv-docs/bin/python -m pip install -r requirements-docs.txt
.venv-docs/bin/zensical build --strict --clean
.venv-docs/bin/zensical serve --dev-addr 127.0.0.1:8000
```

The pinned generator produces `site/`. Check navigation, code blocks, diagrams,
search and project-subpath asset URLs in a browser.

## Check the packages

Build both packages, then run:

```sh
node scripts/check-packages.mjs
```

Package allowlists include compiled runtime files, public examples and the MIT
license. The dashboard package includes the built web bundle as well as its HTML
and public fixture. Build before packing.

## GitHub Pages

The workflow builds on pull requests and publishes from `main` or a manual
dispatch. It uploads the static `site/` directory and uses the GitHub Pages
environment with job-scoped `pages: write` and `id-token: write`; no long-lived
deploy key is required. Select GitHub Actions as the Pages source in the
repository settings.

Generator behavior and configuration follow the
[official Zensical guide](https://zensical.org/docs/create-your-site/).
