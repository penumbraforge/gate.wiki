# Interactive Remediation

Gate's interactive mode presents findings one at a time with single-keypress actions.

## Usage

```bash
gate scan --interactive
gate fix --interactive
```

## Actions

| Key | Action | What It Does |
|-----|--------|-------------|
| `f` | **Fix** | Extract secret to `.env` and rewrite source reference |
| `v` | **Vault** | Encrypt with AES-256-GCM and replace in source |
| `i` | **Ignore** | Add to `.gateignore` (rule-scoped suppression) |
| `c` | **Copy** | Copy the secret value to clipboard |
| `s` | **Skip** | Move to next finding without action |
| `r` | **Respond** | Launch incident response workflow (for PUSHED secrets) |
| `?` | **Explain** | Show detailed rule info and remediation guidance |
| `p` | **Previous** | Go back to previous finding |
| `j` | **Jump** | Jump to a specific finding by number |
| `q` | **Quit** | Exit interactive mode |

## Workflow

For each finding, Gate shows:
- File path and line number with code context
- Rule name and severity
- Exposure assessment (LOCAL / COMMITTED / PUSHED)
- Provider-specific remediation guidance

You press a single key to act. No Enter required.

## Summary

After processing all findings, Gate displays:
- Number of findings fixed, vaulted, ignored, and skipped
- List of modified files
- Any warnings or notes

## Vault Action

When you press `v`, Gate:
1. Encrypts the secret with AES-256-GCM using your local vault key
2. Replaces the secret in the source file with a `VAULT:` reference
3. Records the full encrypted value in `~/.gate/vault-refs.jsonl`

The vault key is stored in `~/.gate/vault.key` with 0600 permissions. The `~/.gate` directory is created with 0700 permissions to prevent access by other users on shared systems.
