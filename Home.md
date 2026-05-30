Welcome to the ClickShield-Platform wiki!

Security Considerations made when building this project. 
* Scanned images for vulnerabilities
* Deployed everything in private networking with restricted security groups. 
* Restrict Node to Node access 
* encrypted EKS cluster secrets using KMS for defense in depths 

┌─────────────────────────────────────────────────────┐
│                    Your VPC                         │
│                                                     │
│  ┌──────────────────┐      ┌──────────────────┐   │
│  │ Private Subnet 1 │      │ Private Subnet 2 │   │
│  │                  │      │                  │   │
│  │  ┌────────────┐  │      │  ┌────────────┐  │   │
│  │  │ EKS ENI    │◄─┼──────┼─►│ EKS ENI    │  │   │
│  │  │ (Control   │  │      │  │ (Control   │  │   │
│  │  │  Plane)    │  │      │  │  Plane)    │  │   │
│  │  └─────▲──────┘  │      │  └──────▲─────┘  │   │
│  │        │         │      │         │        │   │
│  │        │ Private │      │ Private │        │   │
│  │        │  IPs    │      │  IPs    │        │   │
│  │        │         │      │         │        │   │
│  │  ┌─────▼──────┐  │      │  ┌──────▼─────┐  │   │
│  │  │ Worker     │  │      │  │ Worker     │  │   │
│  │  │ Node       │  │      │  │ Node       │  │   │
│  │  └────────────┘  │      │  └────────────┘  │   │
│  └──────────────────┘      └──────────────────┘   │
│                                                     │
└─────────────────────────────────────────────────────┘
         ▲
         │ No Internet Access
         │ (Private endpoint only)

**Knowledge Articles**

GitHub Actions:
[1] https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/

Terraform:
https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_cluster
https://developer.hashicorp.com/terraform/language/backend/s3
https://developer.hashicorp.com/terraform/language/import

Security:
[1] https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html#security-group-restricting-cluster-traffic
[2] https://docs.aws.amazon.com/prescriptive-guidance/latest/encryption-best-practices/eks.html
3[] https://aws.amazon.com/blogs/containers/using-eks-encryption-provider-support-for-defense-in-depth/