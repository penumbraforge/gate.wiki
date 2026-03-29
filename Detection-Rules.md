# Detection Rules

Gate ships with 146 detection rules: 78 built-in rules compiled into the scanner and 68 FORTRESS rules loaded from `rules.json`.

## Built-in Rules (78)

These are compiled directly into `src/cli/rules.js` and cannot be disabled without code changes.

### Cloud Credentials
| Rule ID | Provider | Pattern Prefix | Severity |
|---------|----------|---------------|----------|
| `aws-access-key-id` | AWS | `AKIA[0-9A-Z]{16}` | critical |
| `aws-session-token` | AWS | `ASIA[0-9A-Z]{16}` | critical |
| `gcp-api-key` | GCP | `AIzaSy[A-Za-z0-9_-]{33}` | critical |
| `azure-key` | Azure | Assignment pattern | high |
| `heroku-api-key` | Heroku | Assignment pattern | high |
| `digitalocean-token` | DigitalOcean | `dop_v1_[a-f0-9]{64}` | critical |

### Version Control
| Rule ID | Provider | Pattern Prefix | Severity |
|---------|----------|---------------|----------|
| `github-pat` | GitHub | `ghp_[a-zA-Z0-9]{36,}` | critical |
| `github-oauth` | GitHub | `gho_[a-zA-Z0-9]{36}` | critical |
| `github-fine-grained` | GitHub | `github_pat_[a-zA-Z0-9]{22,}` | critical |
| `gitlab-pat` | GitLab | `glpat-[a-zA-Z0-9_-]{20,}` | critical |
| `gitlab-runner` | GitLab | `GR1348941[a-zA-Z0-9_-]{20,}` | high |
| `bitbucket-token` | Bitbucket | Assignment pattern | high |

### AI Providers
| Rule ID | Provider | Pattern Prefix | Severity |
|---------|----------|---------------|----------|
| `openai-api-key` | OpenAI | `sk-proj-*` (excludes `sk-ant-*`) | high |
| `anthropic-api-key` | Anthropic | `sk-ant-[A-Za-z0-9_-]{80,}` | high |

### Payment
| Rule ID | Provider | Pattern Prefix | Severity |
|---------|----------|---------------|----------|
| `stripe-live-secret` | Stripe | `sk_live_[a-zA-Z0-9]{24,}` | critical |
| `stripe-restricted` | Stripe | `rk_live_[a-zA-Z0-9]{24,}` | critical |
| `twilio-api-key` | Twilio | `SK[a-f0-9]{32}` (hex only) | high |

### Entropy Detection
| Rule ID | Description | Severity |
|---------|-------------|----------|
| `high-entropy-string` | Random-looking strings with Shannon entropy above file-type threshold | medium |

## FORTRESS Rules (68 from rules.json)

These are loaded from `rules/rules.json` and cryptographically signed.

### New in v2.0.1
- **AI Providers**: OpenAI, Anthropic, HuggingFace, Groq, Mistral, Cohere, Replicate
- **Registry Tokens**: npm, PyPI
- **Azure**: Storage Account keys, SAS tokens, AD client secrets, connection strings, DevOps PATs, Cosmos DB keys
- **Tokens**: JWT detection, Supabase service keys, Firebase private keys
- **Generic**: Password assignments in quotes

### Full List

View the complete rule catalog:
```bash
node rules/fortress.js stats
```

## Adding Custom Rules

In `.gaterc`:
```yaml
rules:
  - id: my-custom-rule
    name: My Custom Detection
    pattern: "CUSTOM_[A-Z0-9]{32}"
    severity: high
    remediation: "Rotate in admin dashboard"
```

Custom rules support full regex syntax and are compiled once per scan (cached for performance).
