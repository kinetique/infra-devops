# Terraform Infrastructure

## Description

This repository creates AWS + Cloudflare infrastructure using Terraform.

## Resources created

* Route53 hosted zone
* 2 EC2 instances:

  * web_server
  * app
* DNS records
* Security groups

## Usage

```bash
cd infra

terraform init
terraform plan
terraform apply
```
