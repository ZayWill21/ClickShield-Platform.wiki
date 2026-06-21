<img width="2032" height="1440" alt="image" src="https://github.com/user-attachments/assets/ce1c2756-54ab-47c4-ab9b-79e2579a75b2" />


Developer
    │  git push / pull request
    ▼
┌─────────────────────────────────────────────────────────────┐
│                  SpaceSecAI DevSecOps Software Factory         │
│                                                               │
│  [Source]──▶[Build]──▶[Security Gates]──▶[Release]──▶[Deploy]  │
│                          │  SAST                               │
│                          │  IaC scan                           │
│                          │  Dependency / CVE scan              │
│                          ▼                                     │
│                    PASS │ FAIL → pipeline blocked,             │
│                         │        finding sent to remediation   │
└─────────────────────────┼─────────────────────────────────────┘
                          │ (only passing artifacts)
                          ▼
              ┌───────────────────────────┐
              │  Amazon ECR (FIPS TLS)     │◀── continuous scan
              │  immutable ClickShield img │        │
              └───────────┬────────────────┘        │
                          │ pull (FIPS endpoint)     │
                          ▼                          │
              ┌───────────────────────────┐          │
              │  Runtime cluster           │          │
              │  (ClickShield containers)  │──────────┘
              └───────────┬────────────────┘   Amazon Inspector
                          │  findings              maps image→running
                          ▼                        container, rescans
              ┌───────────────────────────┐        on new CVEs
              │  Findings → Security Hub / │
              │  remediation workflow      │
              └────────────────────────────┘