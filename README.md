# Azure DevOps Pipeline Issue: Service Connection Not Found

## ❗ Problem Statement

The pipeline failed with the following error:

> Job `dev_deploy`: Step input `azureSubscription` references a service connection which could not be found.  
> The service connection does not exist, has been disabled, or has not been authorized for use.

Additionally, when using **Key Vault-backed variable groups**, the pipeline could not resolve the service connection name dynamically.

---

## 🔍 Root Cause

- Azure DevOps service connections **cannot be retrieved from Key Vault variable groups** at runtime.  
- Service connections must exist **at design-time in Azure DevOps**.  
- Key Vault variable groups are only meant for secrets (e.g., passwords, keys, tokens), not service connection names.

---

## 🛠️ Debugging Steps

1. Initially configured variables as:

   ```yaml
   variables:
     - group: nithish-keyvault-secrets
   ```
❌ This failed because azureSubscription was being pulled from Key Vault, which is unsupported.

  - Verified that removing the variable group made the pipeline run correctly, proving the issue was with Key Vault references.

  - Identified that service connection references must be explicitly defined in the pipeline YAML.

---

✅ Resolution
- Kept the Key Vault variable group for secrets:

  ```yaml
  variables:
    - group: nithish-keyvault-secrets
  ```
- Added the service connection as a standard pipeline variable (not from Key Vault):

  ```yaml
  - name: aksSubscription
  value: 'nithish-aks'   # Service connection name in ADO
  ```

- Final reference inside tasks:

  ```yaml
  - task: AzureCLI@2
  inputs:
    azureSubscription: $(aksSubscription)
  ```
  ✅ This ensured the pipeline resolved the service connection at design-time, while still pulling sensitive values from Key Vault at runtime.

---

  🎉 Outcome
- Fixed azure-pipelines.yml.

- Pipeline executed successfully with Key Vault secrets and proper service connection.

- Screenshots were captured showing successful pipeline run.
