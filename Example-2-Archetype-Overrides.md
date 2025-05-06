# Example 2: Archetype Overrides

Customizing the archetype configuration to skip networking.

```hcl
module "caf" {
  source = "Azure/caf-enterprise-scale/azurerm"

  root_id = "alz"
  root_name = "Enterprise Root"
  default_location = "eastus"

  archetype_config_overrides = {
    connectivity = {
      deploy_vnet = false
    }
  }
}