# Git History Scanning

Gate can scan past commits to find secrets that were introduced and later removed -- secrets that still exist in git history.

## Usage

```bash
gate scan --history 10       # Scan last 10 commits
gate scan --history 100      # Scan last 100 commits
gate scan --history all      # Scan entire history
```

## How It Works

1. Runs `git log` to get commit history
2. For each commit, examines the diff (added lines only)
3. Runs the full detection pipeline on added content
4. Reports findings with commit hash, author, date, and file

## Purge Scripts

When history findings are detected, generate a cleanup script:

```bash
gate purge
```

This creates a `git-filter-repo` replacements file that rewrites history to replace each secret with `REDACTED_BY_GATE`.

The replacements file is stored in `~/.gate/` (outside the repository) to prevent accidental commit of the secret values.

### Running the Purge

```bash
# Review the generated script first
cat ~/.gate/purge-script-*.sh

# Run it (creates a backup first)
bash ~/.gate/purge-script-*.sh
```

**Warning**: History rewriting is destructive and affects all collaborators. Coordinate with your team before running purge scripts. Everyone will need to re-clone or rebase after the rewrite.

## File-Type Aware Thresholds

History scanning uses file-type-aware entropy thresholds matching the main scanner:
- Config files (`.env`, `.yml`): 3.8
- Source code (`.js`, `.py`): 4.8
- Default: 4.0
