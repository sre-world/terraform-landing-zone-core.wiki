# User Guide

## 1. Prerequisites

- Terraform 1.3+
- Azure Subscription
- Azure CLI or Service Principal (Contributor + Policy Contributor)
- Azure Storage backend for remote state

## 2. Quickstart

```hcl
module "caf-enterprise-scale" {
  source  = "Azure/caf-enterprise-scale/azurerm"
  version = "5.0.1"

  root_id                  = "alz"
  root_name                = "Enterprise Root"
  default_location         = "eastus"
  deploy_core_landing_zones = true
}
