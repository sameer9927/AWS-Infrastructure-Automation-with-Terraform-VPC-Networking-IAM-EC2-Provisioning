# AWS Infrastructure Automation with Terraform

## Project Overview

This project demonstrates the provisioning and management of AWS infrastructure using **Terraform (Infrastructure as Code)**.

The objective was to design and deploy a basic AWS network architecture consisting of a VPC, public and private subnets, routing, Security Groups, IAM permissions and an EC2 instance.

The infrastructure was deployed in the AWS Mumbai region (`ap-south-1`).

## Architecture

The project implements the following architecture:

- One AWS VPC with CIDR block `10.0.0.0/16`
- Two public subnets across two Availability Zones
- Two private subnets across two Availability Zones
- Internet Gateway for public internet connectivity
- Separate public and private route tables
- Security Groups for web and database access
- IAM Role and Instance Profile for EC2
- Amazon Linux 2023 EC2 instance
- AWS Systems Manager integration for remote instance management

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated virtual network |
| Subnets | Network segmentation |
| Internet Gateway | Public internet connectivity |
| Route Tables | Network traffic routing |
| Security Groups | Instance-level network security |
| IAM | Identity and access management |
| Amazon EC2 | Virtual machine provisioning |
| AWS Systems Manager | Remote instance management |
| Amazon EBS | Persistent storage for EC2 |

## Terraform Concepts Implemented

- Terraform provider configuration
- Resource blocks and data sources
- Resource references and dependencies
- Terraform initialization and validation
- Terraform plan and apply
- Terraform state management
- Importing existing AWS resources into Terraform state
- Infrastructure verification using AWS CLI
- Infrastructure destruction using Terraform

## Network Configuration

**VPC CIDR:** `10.0.0.0/16`

| Subnet | CIDR | Availability Zone |
|---|---|---|
| Public Subnet 1 | `10.0.1.0/24` | ap-south-1a |
| Public Subnet 2 | `10.0.2.0/24` | ap-south-1b |
| Private Subnet 1 | `10.0.11.0/24` | ap-south-1a |
| Private Subnet 2 | `10.0.12.0/24` | ap-south-1b |

The public subnets use a route table with a default route to the Internet Gateway.

The private subnets use a separate route table with local VPC routing. A NAT Gateway was not provisioned in this learning project.

## Security Configuration

Two Security Groups were created:

**Web Security Group**
- HTTP traffic (TCP 80)
- HTTPS traffic (TCP 443)
- Outbound HTTPS traffic (TCP 443) for AWS Systems Manager connectivity

**Database Security Group**
- MySQL traffic (TCP 3306)
- Inbound access restricted to resources associated with the Web Security Group

## IAM and EC2 Configuration

An IAM Role was created for the project EC2 instance.

The role was configured with:
- EC2 trust relationship
- AmazonSSMManagedInstanceCore managed policy
- IAM Instance Profile

The EC2 instance configuration included:
- Amazon Linux 2023
- t3.micro instance type
- 8 GB encrypted gp3 root volume
- Public IPv4 address
- Web Security Group
- IAM Instance Profile

AWS Systems Manager connectivity was successfully verified, with the instance reporting an Online status.

## Project Structure

```text
AWS-Infrastructure-Automation/
│
├── main.tf
├── terraform.tf
├── .terraform.lock.hcl
├── .gitignore
└── README.md
```

Terraform state files and the `.terraform` working directory are excluded from version control.

## Terraform Commands

The following commands were used during implementation:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
terraform state show
terraform import
terraform destroy
```

## Deployment

To deploy the infrastructure:

1. Configure AWS credentials or an appropriate IAM role.
2. Clone this repository.
3. Navigate to the project directory.
4. Initialize Terraform.
5. Review the execution plan.
6. Apply the configuration.

```bash
git clone <https://github.com/sameer9927/AWS-Infrastructure-Automation-with-Terraform-VPC-Networking-IAM-EC2-Provisioning.git>
cd AWS-Infrastructure-Automation

terraform init
terraform validate
terraform plan
terraform apply
```

## Cleanup

To avoid unnecessary AWS charges, destroy the infrastructure after testing:

```bash
terraform destroy
```

Review the proposed deletion before confirming.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Designing AWS VPC architecture.
- Understanding public and private subnet networking.
- Configuring Internet Gateways and route tables.
- Implementing Security Group rules.
- Managing IAM roles and permissions.
- Provisioning EC2 instances using Terraform.
- Integrating EC2 with AWS Systems Manager.
- Understanding Terraform state and resource imports.
- Verifying AWS infrastructure using AWS CLI.
- Managing infrastructure lifecycle and cleanup.

## Project Status

**Completed — Infrastructure successfully provisioned, verified and destroyed.**

This project was developed as part of my hands-on learning journey towards AWS, Infrastructure as Code and DevOps engineering.
