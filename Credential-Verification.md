# Credential Verification

Gate can check if detected secrets are actually live and active by making safe API calls to the provider.

## Usage

```bash
gate scan --verify          # Scan and verify all findings
```

## Supported Providers

| Provider | Method | What It Checks |
|----------|--------|---------------|
| AWS | STS GetCallerIdentity | Whether the access key is active |
| GitHub | GET /user | Whether the PAT has valid permissions |
| GitLab | GET /user | Whether the PAT is valid |
| Stripe | GET /v1/balance | Whether the key accesses a live account |
| SendGrid | GET /v1/api_keys | Whether the key is authorized |
| Twilio | GET /Accounts | Whether the credentials are active |
| GCP | GET /tokeninfo | Whether the token is valid |
| Heroku | GET /account | Whether the token is authorized |
| Slack | GET /auth.test | Whether the token is valid |
| DigitalOcean | GET /v2/account | Whether the token is authorized |

## How Verification Works

1. For each finding, Gate looks up the appropriate verification endpoint
2. Makes a minimal, read-only API call using the detected credential
3. Classifies the result:
   - **ACTIVE** -- the credential is live and working
   - **INACTIVE** -- the credential is expired or revoked
   - **UNKNOWN** -- could not verify (network error, unsupported provider)
4. Adjusts severity: active credentials get severity bumped, inactive get lowered

## Safety

- All verification calls are **read-only** (GET requests only)
- Calls use a **10-second timeout** per provider
- Results are **cached** in `~/.gate/verify-cache.json` (30-minute TTL)
- No data is sent to Gate servers -- all verification happens directly between your machine and the provider API

## Severity Adjustment

| Original Severity | Verification | Adjusted Severity |
|-------------------|-------------|-------------------|
| high | ACTIVE | **critical** |
| high | INACTIVE | low |
| medium | ACTIVE | high |
| medium | INACTIVE | low |
