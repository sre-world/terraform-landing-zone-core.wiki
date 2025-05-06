# Example 1: Minimal Configuration

Deploys core landing zones with default settings.

```hcl
module "caf" {
  source  = "Azure/caf-enterprise-scale/azurerm"
  version = "5.0.1"

  root_id            = "alz"
  root_name          = "Enterprise Root"
  default_location   = "eastus"
}