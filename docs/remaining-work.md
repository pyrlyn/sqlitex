---
title: Remaining work
tags:
  - sqlitex
  - guide
---

# Remaining work

As of 2026-12-31, the repository is a placeholder: it has a name, a logo, a website and these notes,
but no source code. The list below is short on purpose, because the scope is not decided yet. See
[[Overview]] for what the repository holds.

## First

- [ ] **Define the scope and the first extension.** Decide what the project offers, so that work can
  start. Done when the README names the first extension, what it adds to SQLite and who needs it; it
  says how an extension is loaded: as a loadable library, linked into a Rust program, or both; it
  names the supported SQLite versions and platforms; a licence file is added; the overview note
  describes the plan instead of a placeholder. Depends on: owner decision. Source: [[Overview]].

## Then

- [ ] **Set up the crate and its CI.** The first extension can be built and tested on every pull
  request. Done when a Rust workspace builds the first extension; tests load it into SQLite; a CI
  workflow runs the build and the tests. Depends on: the scope decision. Source: [[Overview]].

## In progress

- No open pull requests.
