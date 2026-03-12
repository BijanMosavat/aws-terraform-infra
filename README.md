# AWS Infrastructure with Terraform

Production-ready AWS setup with VPC, EC2 Auto Scaling, Application Load Balancer, and S3 remote state management.

## Infrastructure
- **VPC** — isolated network with public and private subnets
- **ALB** — Application Load Balancer distributing traffic
- **ASG** — Auto Scaling Group running t3.micro instances (scales 1-4)
- **S3** — Remote state backend with versioning and encryption

## Usage
```bash
terraform init
terraform plan
terraform apply
```

## Cleanup
```bash
terraform destroy
```

## Tech
`Terraform` `AWS` `IaC`
