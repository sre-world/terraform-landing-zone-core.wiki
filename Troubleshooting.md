# Troubleshooting

## ❌ terraform init fails

- Ensure the backend storage account exists and is reachable.
- Check if credentials are configured correctly (via Azure CLI or env vars).

## ❌ terraform apply is trying to destroy existing resources

- Did you import existing resources using `terraform import`?
- Check for state drift or mismatched resource names.

## ❌ Policy assignments fail

- Ensure the Service Principal has `Policy Contributor` at the management group level.
