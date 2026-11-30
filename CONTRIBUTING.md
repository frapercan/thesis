# Contributing to the thesis manuscript

This repository holds the LaTeX sources of the doctoral thesis on PROTEA (PROtein
functional Embedding-based Annotation), the open science platform for protein function
prediction built for it, and the build that turns them into the manuscript. Bug reports,
questions and pull requests are welcome.

## Before you start

- Ask questions and report bugs in [issues](https://github.com/frapercan/thesis/issues).
- Report security problems privately, as [SECURITY.md](SECURITY.md) explains.
- Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
- For a change larger than a fix, open an issue first, so that the design is agreed before
  the code is written.

## Branches

`develop` is the development branch and `main` holds what is released. Branch from
`develop` and open the pull request against it. Where `develop` does not exist yet,
branch from `main` and target `main`.

## Pull requests

- Open every pull request as a **draft**, and mark it ready for review only when it is
  complete and its checks pass. The maintainer merges pull requests.
- One purpose per pull request. Its description says why the change is made and how it
  was checked.
- Commit messages and descriptions are written in English and carry no attribution
  lines added by coding assistants (co-author trailers, session links, "generated with"
  footers).

## Local checks

Build the manuscript and run its lint before you push:

```sh
make all
make lint
```

## Writing

- English, with plain punctuation: no em-dashes, no typographic quotes.
- Descriptive names rather than acronyms. One concept keeps one name in code,
  documentation and data; the project's names are recorded in the
  [semantic model](https://github.com/frapercan/protein-function-prediction-semantic-model).

## What contributions fit

The manuscript is written by its author. Reports of errors, broken references or a
failing build are welcome as issues; a pull request that fixes a typo or the build is
welcome as a draft. The author decides what enters the text.

## Licence

The manuscript is licensed under the Creative Commons Attribution 4.0 International
licence ([LICENSE](LICENSE)): it may be shared and adapted with attribution. By
contributing a correction you agree that it is licensed the same way; the author decides
whether it enters the manuscript.
