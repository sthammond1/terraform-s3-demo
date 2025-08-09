# Terraform S3 Bucket Demo

This repository contains a simple Terraform configuration to create an AWS S3 bucket.

## Prerequisites

- Terraform (v1.5.7 or later recommended)
- AWS CLI configured with valid AWS credentials
- An AWS account with permissions to create S3 buckets

## Usage

1. Clone the repository:

   ```bash
   git clone git@github.com:sthammond1/terraform-s3-demo.git
   cd terraform-s3-demo

Initialize Terraform:
terraform init

Review the plan:
terraform plan

Apply the configuration to create the bucket:
terraform apply


To destroy the bucket when no longer needed:
terraform destroy

