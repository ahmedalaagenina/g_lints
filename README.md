# g_lints

Shared analysis options for all our Flutter projects — one source of truth
for lint rules, in two tiers.

## Which tier do I use?

| Your project | Include this | What you get |
|---|---|---|
| **Brand new** | `package:g_lints/strict.yaml` | Full enforcement + strict type modes from day one. Violations never enter the codebase. |
| **Existing / legacy** | `package:g_lints/baseline.yaml` | Every rule visible at info level. Nothing fails the build. Graduate rules locally as you clean up. |

## Installation

In `pubspec.yaml`:

```yaml
dev_dependencies:
  g_lints:
    git:
      url: https://github.com/ahmedalaagenina/g_lints.git
      ref: v1.0.0 # pin a tag — upgrades should be deliberate
```

In `analysis_options.yaml` (new project — that's the whole file):

```yaml
include: package:g_lints/strict.yaml
```

Existing project — baseline plus your own graduation list:

```yaml
include: package:g_lints/baseline.yaml

analyzer:
  errors:
    # Rules THIS project has zero violations of (see policy below):
    avoid_print: error
    use_build_context_synchronously: warning
    # WAITING ROOM — promote when the count reaches 0:
    # unawaited_futures: warning   # 74 left
```

## The elevation policy

A rule is promoted to `warning`/`error` only when it:

1. catches an **always-a-bug** pattern (not style), and
2. has **zero violations** in that codebase.

Protect the future, don't punish the past. Severity elevation is a property
of each project's state, so graduation lists live in each project's
`analysis_options.yaml` — never in this package. When a legacy project's
waiting room is empty, switch its include to `strict.yaml` and delete the
local list.

## Severity cheat-sheet (`flutter analyze`, default flags)

| Level | Effect |
|---|---|
| `info` | Shows in IDE, never fails the build — the learning level |
| `warning` | **Fails** `flutter analyze` and blocks CI |
| `error` | Always fails |

## Changing the rules

Open a PR against this repo. Rule changes ship in a new version tag, so no
project is affected until it bumps its `ref`. Check the *"Deliberately NOT
enabled"* list at the bottom of `baseline.yaml` before proposing a rule —
those were evaluated and rejected on purpose.
