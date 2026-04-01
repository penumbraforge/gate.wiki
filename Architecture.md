# Architecture

Gate is a pure JavaScript CLI tool with zero runtime dependencies beyond `js-yaml`. No build step, no transpilation, no server.

## Module Map

```
bin/gate.js                 CLI entry point, command routing, argument parsing
src/cli/
  scanner.js                Core scanning engine (pattern matching + entropy)
  rules.js                  80 built-in detection rules + rules.json loader
  config.js                 .gaterc config file loader (YAML/JSON)
  ignore.js                 .gateignore pattern matching (glob + rule-scoped)
  output.js                 Terminal formatting (color, severity, code context)
  fixer.js                  Auto-fix engine (extract to .env, rewrite source)
  interactive.js            Interactive remediation TUI (raw mode keypresses)
  verify.js                 Credential verification (live API checks)
  incident.js               Incident response workflow (5-step guided process)
  reporter.js               Report generation (Markdown, HTML, SARIF, JSON)
  audit.js                  Local audit log (append, query, export, verify)
  installer.js              Git hook installer (pre-commit + pre-push)
  exposure.js               Exposure assessment (LOCAL/COMMITTED/PUSHED)
  history.js                Git history scanner + purge script generator
  vault.js                  AES-256-GCM local encryption
  status.js                 Health check display
  init.js                   Interactive project setup
  remediation.js            Fix guidance per secret type
  updater.js                Self-update checker
rules/
  rules.json                68 FORTRESS detection patterns (signed)
  rules.json.sig            HMAC-SHA256 signature
  fortress.js               Rule signing, verification, and testing CLI
```

## Scanning Pipeline

```
Input files
    │
    ▼
[File filtering] ← .gateignore, max_file_size, binary detection
    │
    ▼
[Line-by-line scan] ← pattern matching (cached regexes) + entropy
    │
    ▼
[Multiline scan] ← template literals, concatenated strings, base64
    │
    ▼
[Deduplication] ← keep highest severity per (line, offset, length)
    │
    ▼
[Ignore filtering] ← inline comments, .gateignore rule-scoped patterns
    │
    ▼
[Results] → findings with rule, severity, location, match
```

## Performance Design

- **Regex caching**: All 148 rule patterns are compiled once and reused with `lastIndex` reset per line
- **Early exit**: Binary files, oversized files, and ignored paths are skipped before reading
- **Bottom-up fixing**: When auto-fixing multiple secrets in one file, findings are processed from the last line upward to prevent line number drift
- **Git integration**: Uses `execFileSync` (no shell) for all git operations to prevent command injection

## Security Design

| Component | Protection |
|-----------|-----------|
| Vault encryption | AES-256-GCM with 12-byte NIST IV |
| Vault key storage | `~/.gate/vault.key` with 0600 permissions |
| Gate directory | `~/.gate/` with 0700 permissions |
| Rule integrity | HMAC-SHA256 signature, timing-safe comparison |
| Audit trail | SHA-256 hash chain (all fields covered) |
| Git operations | `execFileSync` with array args (no shell injection) |
| .env files | 0600 permissions, special char quoting |
| Hook template | Uses `git rev-parse --show-toplevel` for reliable repo root |
| Exposure checks | Content-level `git -S` pickaxe (not file-level) |
