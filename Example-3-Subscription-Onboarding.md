# Example 3: Subscription Onboarding

Onboard a subscription and apply policies via the `subscription-onboarding` module.

```hcl
module "subscription_onboarding" {
  source = "git::https://github.com/sre-world/terraform-subscription-onboarding.git"

  subscription_id      = var.subscription_id
  target_mgmt_group_id = "mg-landingzones"
  enforce_policies     = true
}

