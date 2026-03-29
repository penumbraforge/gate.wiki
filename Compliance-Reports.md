# Compliance Reports

Gate generates compliance-mapped reports for auditing and regulatory requirements.

## Usage

```bash
gate report                      # Markdown to stdout
gate report --format html        # HTML report
gate report --format json        # Machine-readable JSON
gate report --format sarif       # SARIF 2.1.0 for GitHub
gate report --output report.html # Write to file
```

## Compliance Frameworks

Each finding is mapped to relevant controls in:

| Framework | Coverage |
|-----------|----------|
| **OWASP Top 10** | A01:2021 (Broken Access Control), A02:2021 (Cryptographic Failures) |
| **NIST 800-53** | IA-5 (Authenticator Management), SC-12 (Cryptographic Key Management) |
| **CIS Controls** | Control 16 (Application Software Security) |
| **SOC 2** | CC6.1 (Logical Access Security), CC6.6 (Security for Transmitted Data) |

## SARIF Output

SARIF (Static Analysis Results Interchange Format) 2.1.0 output is compatible with:
- GitHub Advanced Security / Code Scanning
- Azure DevOps
- Any SARIF-compatible viewer

```bash
gate scan --format sarif > results.sarif
```

Upload to GitHub Code Scanning:
```bash
gate scan --format sarif > results.sarif
gh api repos/{owner}/{repo}/code-scanning/sarifs \
  --method POST \
  -f "sarif=$(gzip -c results.sarif | base64)"
```

SARIF output includes:
- Rule descriptors with severity, description, and help URLs
- Artifact locations with URI-encoded paths
- Rule index mapping for consumer compatibility
- Region data (line number, start column)

## Audit Trail

Gate maintains a local audit log at `~/.gate/audit.jsonl`:
- Every scan is recorded with timestamp, findings, severity counts, and user decisions
- Entries are linked by SHA-256 hash chain for tamper detection
- The hash covers all 12 fields (timestamp, version, commit, files, findings, counts, decisions, verification, exposure, action, details, previous hash)
- Legacy entries (before v2.0.1) use a 7-field hash and are verified with backward compatibility

```bash
gate audit                  # View recent scans
gate audit --stats          # Summary statistics
gate audit --verify         # Check hash chain integrity
gate audit --export json    # Export for external analysis
gate audit --export csv     # Export as CSV (formula-injection safe)
```
