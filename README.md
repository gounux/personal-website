# Personal website

[![Deploy to GitHub Pages](https://github.com/gounux/personal-website/actions/workflows/pages.yaml/badge.svg)](https://github.com/gounux/personal-website/actions/workflows/pages.yaml)
[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/gounux/personal-website/main.svg)](https://results.pre-commit.ci/latest/github/gounux/personal-website/main)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit)](https://github.com/pre-commit/pre-commit)
[![zensical](https://img.shields.io/badge/built%20with-zensical-blue)](https://zensical.org)

Made with [`zensical`](https://zensical.org/).

- install [`uv`](https://docs.astral.sh/uv/), following [the install doc](https://docs.astral.sh/uv/getting-started/installation/) or via `pipx install uv`.

- clone and install dependencies :

```sh
uv sync --lock
```

- serve website locally :

```sh
uv run zensical serve
```
