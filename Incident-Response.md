# Incident Response

When Gate detects a secret classified as **PUSHED** (exposed to remote repositories), it triggers a guided 5-step incident response workflow.

## Usage

```bash
gate incident              # Launch incident workflow
gate scan --interactive    # Press 'r' on a PUSHED finding
```

## The 5 Steps

### Step 1: ROTATE
Immediately revoke and rotate the compromised credential.

Gate provides provider-specific instructions:
- **AWS**: Links to IAM console, CLI commands for key rotation
- **GitHub**: Links to token settings, revocation steps
- **GitLab**: Links to access token management
- **Stripe**: Links to API key dashboard
- **GCP**: Links to service account management
- **Azure**: Links to Azure Portal key management
- **Heroku**: Links to authorization management
- **Slack**: Links to OAuth app settings

### Step 2: AUDIT
Check for unauthorized access using the provider's audit logs.

Gate provides provider-specific audit URLs and instructions for what to look for (unexpected API calls, data access, privilege changes).

### Step 3: CLEAN CODE
Remove the secret from the current codebase.

Gate offers to auto-fix the finding (extract to `.env` with environment variable reference).

### Step 4: SCRUB HISTORY
Remove the secret from git history.

Gate generates a `git-filter-repo` replacements script that rewrites all commits to replace the secret with `REDACTED_BY_GATE`. The script is written to `~/.gate/` (outside the repository) to prevent accidental commit.

### Step 5: DOCUMENT
Record the incident for compliance.

Gate creates an incident record with:
- What was exposed and when
- What actions were taken
- Compliance references (OWASP, NIST, CIS, SOC 2)

## Exposure Assessment

Gate classifies each finding's exposure level:

| Level | Meaning | Confidence |
|-------|---------|------------|
| **LOCAL** | Secret exists only in local workspace | High (content-level git check) |
| **COMMITTED** | Secret is in local commit history but not pushed | High (content-level git check) |
| **PUSHED** | Secret found in remote-tracking history | High (content-level git check) |
| **UNKNOWN** | Cannot determine (not a git repo, or error) | Low |

Gate uses `git log -S` (pickaxe search) to check whether the specific secret content appears in history, not just whether the file has been committed. This prevents false PUSHED classifications for new secrets added to files with existing history.
