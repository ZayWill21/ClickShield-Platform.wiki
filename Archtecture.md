

```markdown
```text
Developer
    │  git push / pull request
    ▼
┌─────────────────────────────────────────────────────────────┐
│                  DevSecOps Software Factory                 │
│                                                             │
│[Source]──▶[Build]──▶[Security Gates]──▶[Release]──▶[Deploy]│
│                          │  SAST                            │
│                          │  IaC scan                        │
│                          │  Dependency / CVE scan           │
│                          ▼                                  │
│                    PASS │ FAIL → pipeline blocked,          │
│                         │        finding sent to            │
│                         │        remediation                │
└─────────────────────────┼───────────────────────────────────┘
                          │ (only passing artifacts)
                          ▼
              ┌───────────────────────────┐
              │  Amazon ECR (FIPS TLS)     │◀── continuous scan
              │  immutable ClickShield img│         │
              └───────────┬───────────────┘         │
                          │ pull (FIPS endpoint)    │
                          ▼                         │
              ┌───────────────────────────┐         │
              │  Runtime cluster          │         │
              │  (ClickShield containers) │─────────┘
              └───────────┬───────────────┘   Amazon Inspector
                          │  findings              maps image→running
                          ▼                        container, rescans
              ┌───────────────────────────┐        on new CVEs
              │  Findings → Security Hub / │
              │  remediation workflow      │
              └───────────────────────────┘