---
name: cfgraft
description: >-
  Use this skill when working with cfgraft to synchronize configuration files
  or agent skills from Git repositories, edit ~/.config/cfgraft/config.yaml,
  use machine-local conditions or home overrides, or resolve cfgraft sync
  conflicts and stale state.
---

# cfgraft

`cfgraft` safely synchronizes files and directories from one or more Git
repositories into local target paths. Git repositories are the source of truth;
local destinations are protected by content-hash state checks so local edits
are never overwritten silently.

## File layout

- `~/.config/cfgraft/config.yaml` — human-editable YAML configuration (always
  under the real user home, even if a `home` override is set).
- `~/.config/cfgraft/state/<source-id>.yaml` — machine-managed content-hash
  state. Do not edit by hand.
- `~/.cache/cfgraft/repos/` — disposable repository caches refreshed by
  `cfgraft sync`. Do not use as working trees.
- `~/.config/cfgraft/condition-<NAME>` — optional regular file enabling entries
  tagged with `condition: NAME`.
- `~/.config/cfgraft/home` — optional file containing an absolute path override
  for `~/` targets only.

## Commands

```bash
cfgraft validate                # Validate YAML and list sources, mappings, and condition status (no Git/network)
cfgraft diff                    # Compare cached sources with local destinations (no Git fetch)
cfgraft diff --verbose          # Include no-op details
cfgraft sync --dry-run          # Refresh repo caches and preview changes without writing
cfgraft sync                    # Refresh repo caches and apply safe changes
cfgraft sync --dry-run --force  # Preview overwriting conflicts / adopting unmanaged files
cfgraft sync --force            # Apply changes including conflict overwrites
cfgraft config                  # Print configuration format summary
cfgraft version                 # Print version info
```

Set `NO_COLOR=1` to disable colored output. Boolean flags also honor
`CFGRAFT_DRY_RUN`, `CFGRAFT_FORCE`, and `CFGRAFT_VERBOSE` (`true`/`false`/`1`/`0`);
explicit CLI flags override environment variables. Flags belong after the
subcommand (`cfgraft sync --dry-run`, not `cfgraft --dry-run`).

## Configuration format

Use block-style YAML in `~/.config/cfgraft/config.yaml`:

```yaml
sources:
  dotfiles:
    repo: https://github.com/example/dotfiles.git
    ref:
      type: branch    # branch, tag, or commit
      name: main
    mappings:
      - source: .config/cfgraft/config.yaml
        target: ~/.config/cfgraft/config.yaml
      - source: .agents/skills/
        target: ~/.agents/skills/
      - source: machines/mac/.agents/skills/
        target: ~/.agents/skills/
        condition: mac
```

Key rules:
- `source` is relative to the repository root (`.` means repo root). File maps
  to file; directory mirrors its contents recursively, preserving permissions.
- `target` must be an absolute path, `~/...`, or `"~"` (quoted so YAML does not
  parse `~` as null). `$HOME` and `~user` are not expanded.
- Multiple mappings may target overlapping directories as long as no two source
  files resolve to the same destination file.
- Symlinks in source repos are warned and skipped.

## Machine-local conditions

Attach `condition: NAME` to a source or mapping to enable it only on machines
where `~/.config/cfgraft/condition-NAME` exists as a regular file (`touch` to
enable, `rm` to disable). Names must start with an ASCII letter or digit and
contain only ASCII letters, digits, `_`, or `-` (case-sensitive).

Disabling a condition has the same effect as removing the mapping: the next
`cfgraft sync` prunes its state without deleting destination files.

## Self-managing `config.yaml`

A mapping can target `~/.config/cfgraft/config.yaml` itself. When `cfgraft sync`
detects an update to its own config, it validates the replacement and re-plans
all enabled sources and mappings in the same invocation (`planning with updated
configuration`).

**Important bootstrap caveat:** If a commit deletes or moves a previously mapped
source path at the same time it removes/updates that mapping in `config.yaml`,
an older local `config.yaml` will fail during cache validation before it can
pull the new config. Either:
1. Update `config.yaml` in a first commit before deleting the old path, or
2. Copy the updated `config.yaml` to `~/.config/cfgraft/config.yaml` locally,
   then run `cfgraft sync`.

## Safety model and conflict resolution

`cfgraft` only overwrites or deletes a destination file when it matches the
last hash recorded in `~/.config/cfgraft/state/`.

1. **Inspect drift first:** Run `cfgraft sync --dry-run` (to refresh caches and
   see the plan) and `cfgraft diff` (to see unified diffs of modified files).
2. **If local edits should be kept:** Copy or port the local changes back into
   the source Git repository, commit and push them, then run `cfgraft sync`.
3. **If the repo version should win (or to adopt an existing unmanaged file
   whose content differs):** Preview with `cfgraft sync --dry-run --force`,
   verify every overwritten path is intended, then apply with
   `cfgraft sync --force`.
4. **Removed sources or mappings:** Removing an entry from `config.yaml` prunes
   its state (`stale ... no longer referenced by config`) but **does not delete
   destination files**. Remove unwanted leftover files manually.
5. **Removed files inside a still-mapped directory:** If unmodified locally,
   `cfgraft sync` safely deletes them; if modified locally, it raises a
   conflict.
