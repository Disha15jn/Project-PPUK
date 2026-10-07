<<<<<<< HEAD
# PPUK Data Platform Landing Zone

Terraform infrastructure-as-code for the PPUK Tier 1 Data Platform landing zone described in the technical requirements PDF.

## Scope

This repository provisions Azure landing zone resources only. It does not migrate SQL databases, deploy SSIS packages, refactor ETL pipelines, move production data, or configure reports.

Resource groups, the VNet, and its subnets are assumed to be pre-provisioned by the platform team and are looked up via data sources by the names defined in `locals.tf`.

## Azure Verified Modules

The implementation uses Azure Verified Modules for the main Azure resources:

- Log Analytics workspace
- Key Vault (RBAC authorization)
- Storage accounts (ADLS Gen2, AAE blob, function-app storage)
- SQL Managed Instance
- Data Factory (SSIS IR + optional native)
- Optional Azure Machine Learning workspace
- Optional Databricks workspace
- Function App (linux, AVM web-site)

Native AzureRM resources are used for items not covered by AVM: Azure Purview (`azurerm_purview_account`), the Function App App Service Plan / App Insights, storage lifecycle policy, ADLS filesystems, and RBAC role assignments wiring system-assigned managed identities into Key Vault, ADLS, Blob, and Purview.

## Environments

- `dev`
- `test`
- `uat`
- `preprod`
- `prod`

## Validate

Terraform is required locally.

```bash
./scripts/validate.sh
```

## Plan

```bash
cd terraform
terraform init
terraform plan -var-file=envs/dev.tfvars
```

## Pre-Deployment Decisions

Confirm these before the first `terraform apply`:

- Whether the asset code must be `ppuk` or `puk`.
- Subscription IDs and remote backend storage for each environment.
- CIDR ranges that do not conflict with PPG hub/spoke networking.
- Required private DNS zone ownership model.
- PPG Calandra mandatory tag names and allowed values.
- Whether SQL MI bootstrap should allow temporary SQL auth or Entra-only setup.
- Whether production requires SQL MI geo-replication immediately.
- Whether Microsoft Purview is existing and should be integrated by ID instead of provisioned. Purview is a tenancy-wide singleton (`ppg-apv-ppuk-uks-001`); set `manage_purview = false` in environments where it has already been deployed.
- Whether the Function App needs VNet integration (`enable_function_app_vnet_integration`). Requires a pre-provisioned `snet-function-app` subnet delegated to `Microsoft.Web/serverFarms`.
- Sentinel / Log Analytics workspace target if centralised outside this subscription.
- Exact Azure DevOps project and service connection names.
=======
# PPUK_Data_Platform_Standardization
>>>>>>> d71ee58cb5e69daa6c0b9a7fcc921c49ee382ea2


Hi @Disha Jain

Thanks for getting the landing-zone code in so quickly! The structure looks good and matches what our roots were written against, which is the most important thing!. 

Below are a few points we need to close before a first dev apply, grouped by the three things that matter most to us. Happy to walk through these on a call if needed;

Things that will fail an apply, or that our roots need and cannot find at present
outputs.tf declares private_dns_zone_ids twice inside the network object. Terraform rejects the duplicate, so nothing is published until one copy goes.

The network object has no databricks_subnets. Each workspace needs its host and container subnet, with resource ID and name, keyed by workspace (anl everywhere, ops too in prd). Production therefore needs two subnet pairs; today there is one. These names are force-new on the workspace, so they need settling before dev is applied. Can you add the attribute and confirm the two pairs for production?

The law and pdns provider aliases have no features {} block, so the terraform validate fails. Every name and address space in local.tf is still a placeholder. Could you share the real values, ideally as a tracked environments/<env>.tfvars per environment?

local.tf names a Databricks and a storage resource group as well as the network one. Our platform terraform code root creates those two. Is the intent for the landing zone to own them? Either way works, but only one root can create them. Let me know in response and I can change my code to not create them and use the ones you create instead.

Both pipelines pass -var values for admin_password and msi_client_id, which neither
root declares, and point at var-file paths that do not exist (infra/10-landing-zone/envs/ and 20-platform-services/environments/ without the infra/ prefix). Terraform rejects an undeclared -var, so the plan step fails as written.

The changes to infra/20-platform-services/main.tf remove the private_endpoint input from both storage modules, which the wrapper requires, so validate and the unit tests fail. The intent, leaving DNS zone groups to Azure Policy, is already supported by a manage_dns_zone_group = false flag in every wrapper. We propose reverting that edit and setting the flag ourselves. Can you confirm policy creates and registers the zone groups for blob, dfs, vault and databricks_ui_api endpoints in these subscriptions?

Can you confirm How does this VNet resolve the hub's private DNS zones (VNet link, policy, or hub forwarding)? 
Question RE multiple States
10.LZone.yml and 20-Platform.yml both use the state file dpx_data_dev.tfstate in the same backend container. Two roots sharing one state means the second apply plans to destroy the first root's resources. Our understanding was one state per root per environment, for example landing-zone/dev.tfstateand platform-services/dev.tfstate. Is the single state intentional, and if so what drives it?

The TF-Backend-GWC variable group names the state storage account. Is that one account for every environment or one per tier, and has it been provisioned yet? We would like the
production pipeline identity to need no rights on non-production storage.
Passing the landing-zone outputs to our data platform infra root
Our preferred method is unchanged from the README: after each landing-zone apply, publish terraform output -json as network-<env>.json to a new outputs container in the state storage account; our platform pipeline downloads it and runs our resolve step before terraform init. It needs a post-apply and a pre-init step in the shared template, Storage Blob Data Contributor on that container for your pipeline identity, and Storage Blob Data Reader for ours. Is that workable with terraform-actions.yml? Could we have read access to PPG-AVM-Shared/pipeline-templates, or a copy of the template, so we can propose exact YAML?

If the above is not how you would prefer to work, as after all Hexaware will be owning the deployment and infra side of the platform. We are happy to adapt our code instead, in either of two ways, if you prefer:
Our platform root reads the landing-zone state directly with terraform_remote_state. That needs our pipeline identity to have read access to your state container.
Our platform root looks the network up by name with data sources, with no handoff file at all. That needs the exact, final names of every resource the landing zone creates per
environment, resource group, VNet, each subnet, each NSG and route table.
Which of the three would you rather we build to?

Whichever carrier we use, we will adopt your single network output object as the contract
shape rather than the five separate outputs our README asked for, and we will add a second environmentoutput check on our side. The attribute names and nesting inside network (databricks_subnets.anl.host.id, for instance) are read by name downstream, so they are the one part we would ask you to keep exactly as our fixture shows.

Please do let me know if you have any additional questions or concerns.

Best, Tom
