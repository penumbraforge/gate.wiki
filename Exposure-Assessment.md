# Exposure Assessment

Gate classifies each finding's exposure level to determine the appropriate remediation path.

## Levels

| Level | Meaning | Action Required |
|-------|---------|----------------|
| **LOCAL** | Secret exists only in your working directory | Fix before committing |
| **COMMITTED** | Secret is in local git history but not pushed | Fix and consider amending/rebasing |
| **PUSHED** | Secret found in remote-tracking branches | Full incident response (rotate, audit, scrub) |
| **UNKNOWN** | Cannot determine (not a git repo, or error) | Treat as potentially exposed |

## How It Works

Gate uses **content-level** git checks when the secret value is available:

1. **Pickaxe search** (`git log -S <secret>`) -- checks if the specific secret string appears in remote history
2. If found in remote refs → **PUSHED**
3. If found in local refs but not remote → **COMMITTED**
4. If not found in any commit → **LOCAL**

When the secret value is unavailable (e.g., truncated entropy match), Gate falls back to **file-level** checks with reduced confidence:
- Was the file ever pushed? → PUSHED (medium confidence)
- Was the file ever committed? → COMMITTED (medium confidence)

## Why Content-Level Matters

Previous versions checked whether the *file* appeared in git history. This caused false PUSHED classifications: a new secret added to `config.js` (a file that was pushed years ago) would be classified as PUSHED even though the secret itself was never committed.

Content-level checks eliminate this class of false positives by looking for the actual secret string in the diff history.

## Integration with Incident Response

- **LOCAL** findings → simple fix (extract to .env)
- **COMMITTED** findings → fix + consider rewriting local history
- **PUSHED** findings → trigger full incident response workflow (rotate, audit, clean, scrub, document)
