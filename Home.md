# Welcome to the ClickShield-Platform Wiki!

**ClickShield-Platform** is an end-to-end DevSecOps project deploying the ClickShield phishing-detection web app on Amazon EKS with Infrastructure as Code (Terraform), automated security scanning, GitOps delivery, and full observability.

---

## Security Considerations

The following security decisions were made when building this project:

1. **Container Image Vulnerability Scanning** — All container images are scanned for vulnerabilities prior to deployment to ensure only hardened, trusted images run in the cluster.

2. **Private Networking with Restricted Security Groups** — All infrastructure is deployed within private networking. Security groups are configured with least-privilege rules to restrict inbound and outbound traffic.

3. **Restricted Node-to-Node Access** — Inter-node communication is restricted to prevent lateral movement within the cluster, limiting the blast radius of any potential compromise.

4. **EKS Secrets Encryption with AWS KMS** — EKS cluster secrets are encrypted using AWS Key Management Service (KMS), providing defense in depth for sensitive data at rest within the Kubernetes secrets store.

> **Note:** IAM roles were intentionally *not* created using Terraform to maintain confidentiality of permissions within the AWS account.

---

## Troubleshooting Tips

- **View AWS CloudTrail** for detailed errors and API operations made by Terraform during provisioning and updates. CloudTrail provides an audit trail of all API calls, which is invaluable for diagnosing deployment failures or unexpected resource behavior.

---

## Security References

| # | Resource | Link |
|---|----------|------|
| 1 | EKS Security Group Requirements — Restricting Cluster Traffic | https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html#security-group-restricting-cluster-traffic |
| 2 | AWS Encryption Best Practices for EKS | https://docs.aws.amazon.com/prescriptive-guidance/latest/encryption-best-practices/eks.html |
| 3 | Using EKS Encryption Provider Support for Defense in Depth | https://aws.amazon.com/blogs/containers/using-eks-encryption-provider-support-for-defense-in-depth/ |

---

## Compliance

- **FedRAMP High Compliant** — Amazon EKS is FedRAMP High compliant, meeting rigorous federal security standards.
  - Reference: https://aws.amazon.com/about-aws/whats-new/2021/04/amazon-eks-is-now-fedramp-high-compliant/

---

## Observability

*Section in progress — details to be added.*
**Knowledge Articles**

| # | Resource | Link |
|---|----------|------|
| 1 |GitHub Actions | https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/
| 2 | GitHub Actions Argo CD |  https://docs.aws.amazon.com/eks/latest/userguide/argocd-projects.html
| 3 | 

| # | Resource | Link |
|---|----------|------|
| 1 | Terraform eks_cluster | https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_cluster
| 2 | Terraform backend | https://developer.hashicorp.com/terraform/language/backend/s3
| 3 | Terraform import | https://developer.hashicorp.com/terraform/language/import

Terraform:

| # | Resource | Link |
|---|----------|------|
| 1 | restricting-cluster-traffic | https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html#security-group-restricting-cluster-traffic
| 2 | encryption-best-practices | https://docs.aws.amazon.com/prescriptive-guidance/latest/encryption-best-practices/eks.html
| 3 | defense-in-depth | https://aws.amazon.com/blogs/containers/using-eks-encryption-provider-support-for-defense-in-depth/

## Improvements
1. CIS Compliance — Make this cluster CIS compliant using security-hardened AMIs for EKS (CIS Amazon Linux 2023 Benchmark Level 2). Reference: https://github.com/awslabs/security-hardened-amis-for-eks#-overview-of-the-solution
2. Prometheus — Set up Prometheus for cluster metrics collection and alerting.