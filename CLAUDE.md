# CLAUDE.md

An agent-based model of the Lloyd's insurance market, built to test whether capital supply and demand drive the underwriting cycle. No code yet. It supersedes rinsanity, from which nothing carries forward.

## Scope

@docs/scope.md

## Guides

The Global, Agentic development and Project knowledge Guides, and the Emergent systems Guide (an agent-based model is an emergent system). No Stack is chosen yet; the Stack's Guide applies once one is.

## How the knowledge is laid out

The Project knowledge Guide's three layers, each created when there is something to write:
- **Domain**: `docs/lloyds/`, the market as the scope needs it, every claim sourced with a note of evidence quality.
- **System design**: `docs/system-design/`, the substrate and each hypothesis's build, in the present tense.
- **Vocabulary**: `CONTEXT.md`.

Work is tracked in the repo's GitHub Issues.

## Checks and CI

- **The check is `uvx pre-commit@4.7.0 run --all-files`**, and CI (`.github/workflows/ci.yml`) runs exactly that. pre-commit only sees tracked files, so stage new ones first.
- **pre-commit is pinned by the version in that command**, here and in `ci.yml`. Change both together.
- **Every hook is a pinned remote hook repo** (`rev:` in `.pre-commit-config.yaml`): pre-commit-hooks, actionlint (with `shellcheck-py` as an additional dependency) and shellcheck.
- **Merge only once the CI job `pre-commit` is green** (`gh pr checks <n> --watch`). GitHub doesn't enforce it (see *Deviations*).

## Deviations

- **No Stack Guide yet, so pre-commit runs through `uvx`** with remote hook repos. When a Stack is chosen, its Guide's setup replaces this.
- **`main` has no ruleset or branch protection.** The repo is private on a free plan, where GitHub offers neither. If that changes, the ruleset requires the job name `pre-commit`.
