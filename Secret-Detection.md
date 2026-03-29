# Secret Detection

Gate uses a dual detection approach: **pattern matching** (146 rules) and **entropy analysis**.

## Detection Pipeline

1. **File Input** -- reads file content line by line
2. **Pattern Matching** -- tests each line against 78 built-in regex rules + 68 FORTRESS rules from `rules.json`
3. **Entropy Analysis** -- detects random-looking strings in quoted values (Shannon entropy)
4. **Deduplication** -- when multiple rules match the same location, keeps the highest-severity match
5. **Ignore Filtering** -- applies `.gateignore` patterns and inline suppression comments
6. **Results** -- findings with rule ID, severity, line number, and match context

## Rule Categories

### Built-in Rules (78)

| Category | Examples | Count |
|----------|----------|-------|
| Cloud Credentials | AWS AKIA/ASIA keys, GCP API keys | 8 |
| API Keys | GitHub PATs, Stripe, SendGrid, Twilio | 15 |
| AI Provider Keys | OpenAI, Anthropic, HuggingFace, Groq, Mistral | 8 |
| Database | MongoDB URIs, connection strings | 4 |
| Private Keys | RSA, EC, DSA, PGP key blocks | 5 |
| Infrastructure | Vault tokens, Terraform, Kubernetes | 6 |
| PII | SSN, credit card numbers | 2 |
| Generic | Passwords, tokens, base64 secrets | 8 |
| Cloud Platforms | Vercel, Netlify, Railway, Fly.io, Heroku | 12 |
| SaaS | Linear, Notion, Clerk, Postman, Databricks | 10 |

### FORTRESS Rules (68 from `rules.json`)

Cryptographically signed rule set covering:
- **AWS** -- long-term access key IDs (AKIA), temporary credentials (ASIA), secret access key values
- **Azure** -- Storage Account keys, SAS tokens, AD client secrets, connection strings, DevOps PATs, Cosmos DB keys
- **AI Providers** -- OpenAI `sk-proj-*`, Anthropic `sk-ant-*`, HuggingFace `hf_*`
- **Registry Tokens** -- npm `npm_*`, PyPI `pypi-*`
- **Tokens** -- JWT `eyJ*` detection, Supabase service keys, Firebase private keys
- **PII** -- SSN with invalid-range exclusion, credit cards with issuer-prefix validation

### Entropy Detection

For any quoted string 20+ characters, Gate calculates Shannon entropy. Thresholds vary by file type:

| File Type | Threshold | Rationale |
|-----------|-----------|-----------|
| Config files (`.env`, `.yml`, `.yaml`) | 3.8 | Secrets more likely in config |
| Source code (`.js`, `.py`, `.go`) | 4.8 | Higher bar to avoid FPs on code |
| Minified files (`.min.js`) | 5.0 | Very high bar for compressed code |

Strings that look like paths, URLs, template literals, or natural language are excluded from entropy checks.

## Custom Rules

Add custom rules in `.gaterc`:

```yaml
rules:
  - id: my-internal-key
    name: Internal Service Key
    pattern: "SVC_[A-Z0-9]{40}"
    severity: critical
    remediation: "Rotate in internal key management system"
```

Custom rules are compiled once and cached for performance.

## Rule Integrity

The `rules.json` file is cryptographically signed with HMAC-SHA256. On first scan, Gate verifies the signature to detect accidental corruption. The signing key can be overridden via `FORTRESS_SIGNING_KEY` environment variable for CI/production deployments.
