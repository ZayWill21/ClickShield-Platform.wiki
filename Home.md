Welcome to the ClickShield-Platform wiki!

Security Considerations made when building this project. 
* Scanned images for vulnerabilities
* Deployed everything in private networking with restricted security groups. 
* Restrict Node to Node access 
* encrypted EKS cluster secrets using KMS for defense in depths 

Notes:
I did not create IAM role using Terraform to maintain confidenuality with permissions with my account

Troubleshooting Tips
- View cloudtrail for details errors and api operations made by terraform

**Knowledge Articles**

GitHub Actions:
[1] https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/
[2] Argo CD https://docs.aws.amazon.com/eks/latest/userguide/argocd-projects.html

Terraform:
https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/eks_cluster
https://developer.hashicorp.com/terraform/language/backend/s3
https://developer.hashicorp.com/terraform/language/import

Security:
[1] https://docs.aws.amazon.com/eks/latest/userguide/sec-group-reqs.html#security-group-restricting-cluster-traffic
[2] https://docs.aws.amazon.com/prescriptive-guidance/latest/encryption-best-practices/eks.html
3[] https://aws.amazon.com/blogs/containers/using-eks-encryption-provider-support-for-defense-in-depth/

Compliance:
EKS is FedRAMP complaint - https://aws.amazon.com/about-aws/whats-new/2021/04/amazon-eks-is-now-fedramp-high-compliant/

Observability: 
* hardening Kubernetes environments, managing deployment security, and supporting continuous monitoring

Scanning:
I can using Trivy to scan my kubernetes configures, the application image, abd terraform files. 
I am using SonarQube for SCA for the code. 

What to improve:
Make this cluster CIS compliant - https://github.com/awslabs/security-hardened-amis-for-eks#-overview-of-the-solution (CIS_Amazon_Linux_2023_Benchmark_Level_2) 
Set Up Prometheus 