1. System Overview & Data Flow Diagram
                ┌──────────────────────── TB1: PUBLIC INTERNET ────────────────────────┐
   ┌──────────┐ │  POST /api/check-url (user-supplied URL)                              │
   │ End User │─────────────────────────────┐                                          │
   │ (browser)│◄────────────────────────────┘  SPA assets + scan verdict               │
   └──────────┘ │              HTTP:80 (DEMO — NO TLS)                                  │
   (Actor)      └──────────────────────────┬────────────────────────────────────────────┘
                                            ▼
   ┌══════════════════ TB2: AWS ACCOUNT 298350610133 / VPC (us-east-1) ══════════════════┐
   ║                                        ▼                                              ║
   ║   ┌──────────────────────┐  provisioned by   ┌─────────────────────────┐            ║
   ║   │ ALB (internet-facing)│◄──────────────────│ AWS LB Controller        │            ║
   ║   │ Gateway API: alb-gw  │  (Pod Identity)   │ (kube-system) + Pod ID SA│            ║
   ║   └──────────┬───────────┘                   └─────────────────────────┘            ║
   ║   ┌══════════▼════════════════ TB3: EKS CLUSTER (ns: default) ════════════════════┐ ║
   ║   ║          │ HTTP                                                                ║ ║
   ║   ║   ┌──────▼───────────┐  /api proxy   ┌──────────────────────┐                 ║ ║
   ║   ║   │ nginx frontend   │──────────────►│ backend API          │  reads          ║ ║
   ║   ║   │ SPA + reverse-px │  HTTP :8001   │ Node20/Express        │────┐            ║ ║
   ║   ║   │ Process          │◄──────────────│ POST /api/check-url   │    │            ║ ║
   ║   ║   └──────────────────┘               │ Process               │    ▼            ║ ║
   ║   ║         ▲                            └──────────┬───────────┘  ┌──────────────┐║ ║
   ║   ║         │ NetworkPolicy: only                  │ HTTPS 443     │ K8s Secret   │║ ║
   ║   ║         │ frontend→backend:8001                │ (egress)      │ GSB API key  │║ ║
   ║   ║   ──────┴──────────────────────────────────────│───────────── │ DATA STORE   │║ ║
   ║   ╚═════════════════════════════════════════════════│═════════════└──────────────┘╝ ║
   ╚═══════════════════════════════════════════════════════│═══════════════════════════════╝
                                                            ▼
                ┌──────────── TB4: 3RD-PARTY SaaS ──────────────────────┐
                │  Google Safe Browsing API (Actor) — internet 443      │
                └────────────────────────────────────────────────────────┘

   ───────────────────────────── TB5: CI/CD SUPPLY CHAIN ─────────────────────────────
   ┌──────────┐  push  ┌───────────────┐ build+Trivy ┌────────┐  pull   ┌──────────┐
   │ Developer│───────►│ GitHub repo   │────────────►│  ECR   │────────►│ EKS nodes│
   │ (Actor)  │        │ +GH Actions   │  gate→push  │ images │ (ArgoCD)│          │
   └──────────┘        │ + clones      │             └────────┘   sync  └──────────┘
                       │ upstream app  │
                       └───────────────┘