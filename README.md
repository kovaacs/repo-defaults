# repo-defaults

[![set repo defaults](https://github.com/kovaacs/repo-defaults/actions/workflows/main.yml/badge.svg)](https://github.com/kovaacs/repo-defaults/actions/workflows/main.yml)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)](.github/workflows/main.yml)

GitHub has no account-wide default for "Automatically delete head branches",
"Allow auto-merge" or the allowed merge methods. This repo runs a daily GitHub
Actions workflow that, for every non-archived repository I own (forks included),
turns on branch deletion and auto-merge and allows only squash merging.

Inspired by [asottile/set-delete-branch-on-merge](https://github.com/asottile/set-delete-branch-on-merge).

## Setup

- create a fine-grained personal access token with access to **All repositories**
  and the **Administration: Read and write** repository permission
- add it as the repository secret `GH_TOKEN`
- run the workflow manually once, or wait for the daily run

Note: auto-merge can't be enabled on private repos on the GitHub Free plan;
the API ignores it there.
