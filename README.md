# azure-iac-provisioning

Infrastructure as Code templates (Terraform + ARM) for provisioning Azure VMs, VNets, NSGs, and storage accounts.

## Overview

This repository provides reusable IaC templates for standing up core Azure infrastructure — virtual machines, virtual networks, network security groups, and storage accounts — using both Terraform and native ARM templates, so teams can choose the tool that fits their existing pipelines.

## Prerequisites

- Azure CLI installed and authenticated (`az login`)
- Terraform >= 1.5 (for the Terraform templates)
- An Azure subscription with Contributor access
- Service principal credentials configured for automated deployments

## Deployment Steps

1. Clone the repository and select the desired template directory (`terraform/` or `arm/`)
2. Update the variables file (`variables.tf` or `parameters.json`) with your environment values (region, resource group, naming prefix)
3. Initialize the working directory: `terraform init` (Terraform) or validate the template with `az deployment group validate` (ARM)
4. Review the execution plan: `terraform plan` or `az deployment group what-if`
5. Apply the deployment: `terraform apply` or `az deployment group create`
6. Verify resources in the Azure Portal or via `az resource list`

## Tech Stack

Terraform · ARM Templates · Azure CLI
