# Examples

## Example 1: Minimal Configuration

Deploy core landing zones and logging with default parameters.

```hcl
module "caf" {
  source  = "Azure/caf-enterprise-scale/azurerm"
  version = "5.0.1"

  root_id                  = "alz"
  root_name                = "Enterprise Root"
  default_location         = "eastus"
}


## Example 2: Custom Archetypes and Policy Overrides

module "caf" {
  source  = "Azure/caf-enterprise-scale/azurerm"
  version = "5.0.1"

  root_id                  = "alz"
  root_name                = "Enterprise Root"
  default_location         = "eastus"

  archetype_config_overrides = {
    connectivity = {
      deploy_vnet = false
    }
  }
}
