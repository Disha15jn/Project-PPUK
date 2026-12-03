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







Three versions of the pipeline

All three do the same job: pull, scan, and push to ACR only if the scan passes. They differ in how you plug them in.

Version	Use it when
1. Standalone	You're starting fresh and want one file that does everything
2. Reusable template	You already have a pipeline and want to add "scan and push" as a step
3. Generic scanner template	You want to swap Trivy for another tool (Grype, Snyk, etc.) without rewriting the pipeline
Version 1: Standalone pipeline

Save as azure-pipelines.yml. This is the earlier script, plus a saved scan report.

yaml
trigger: none

pool:
  vmImage: ubuntu-latest

variables:
  sourceImage: 'docker.io/library/nginx'
  imageTag: '1.27-alpine'
  acrName: 'myregistry'
  targetRepo: 'nginx'
  azureServiceConnection: 'my-azure-service-connection'

steps:
  - script: docker pull $(sourceImage):$(imageTag)
    displayName: Pull image

  - script: |
      curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
      trivy --version
    displayName: Install Trivy

  # Saves a full report (all severities) but never fails the pipeline
  - script: |
      trivy image --format json --output $(Build.ArtifactStagingDirectory)/trivy-report.json $(sourceImage):$(imageTag)
    displayName: Generate scan report

  - task: PublishBuildArtifacts@1
    displayName: Save report
    condition: always()
    inputs:
      PathtoPublish: $(Build.ArtifactStagingDirectory)/trivy-report.json
      ArtifactName: trivy-report

  # This is the gate: fails the pipeline on HIGH/CRITICAL
  - script: |
      trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $(sourceImage):$(imageTag)
    displayName: Scan gate (fails on HIGH/CRITICAL)

  - task: AzureCLI@2
    displayName: Push to ACR
    inputs:
      azureSubscription: $(azureServiceConnection)
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        az acr login --name $(acrName)
        docker tag $(sourceImage):$(imageTag) $(acrName).azurecr.io/$(targetRepo):$(imageTag)
        docker push $(acrName).azurecr.io/$(targetRepo):$(imageTag)
Version 2: Reusable template for an existing pipeline

Here the scan-and-push logic lives in its own file. Your existing pipeline just calls it and tells it which image to use.

File 1: templates/scan-and-push-trivy.yml (put it in your repo)

yaml
parameters:
  - name: sourceImage        # full name with tag, e.g. docker.io/library/nginx:1.27-alpine
    type: string
  - name: acrName
    type: string
  - name: targetRepo
    type: string
  - name: targetTag
    type: string
  - name: azureServiceConnection
    type: string
  - name: severity
    type: string
    default: 'HIGH,CRITICAL'

steps:
  - script: docker pull ${{ parameters.sourceImage }}
    displayName: Pull image

  - script: |
      curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin
    displayName: Install Trivy

  - script: |
      trivy image --severity ${{ parameters.severity }} --ignore-unfixed --exit-code 1 ${{ parameters.sourceImage }}
    displayName: Trivy scan gate

  - task: AzureCLI@2
    displayName: Push to ACR
    inputs:
      azureSubscription: ${{ parameters.azureServiceConnection }}
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        az acr login --name ${{ parameters.acrName }}
        docker tag ${{ parameters.sourceImage }} ${{ parameters.acrName }}.azurecr.io/${{ parameters.targetRepo }}:${{ parameters.targetTag }}
        docker push ${{ parameters.acrName }}.azurecr.io/${{ parameters.targetRepo }}:${{ parameters.targetTag }}

File 2: your existing pipeline (add this where you want the step to run)

yaml
steps:
  # ... your existing steps ...

  - template: templates/scan-and-push-trivy.yml
    parameters:
      sourceImage: 'docker.io/library/nginx:1.27-alpine'
      acrName: 'myregistry'
      targetRepo: 'nginx'
      targetTag: '1.27-alpine'
      azureServiceConnection: 'my-azure-service-connection'

  # ... your existing steps ...

If your existing pipeline gets the image name from somewhere else (a variable, or another pipeline's output), pass that in sourceImage, for example sourceImage: $(myImageVariable).

If the image comes from a private registry instead of public Docker Hub, add a login step before the template, using the Docker@2 task with command: login and your registry's service connection.

Version 3: Generic template (any scanning tool)

The template doesn't know about any specific tool. You tell it how to install the scanner and what command to run. The only rule: the scan command must exit with a non-zero code when it finds problems. That is what stops the pipeline before the push.

File 1: templates/scan-and-push-generic.yml

yaml
parameters:
  - name: sourceImage
    type: string
  - name: acrName
    type: string
  - name: targetRepo
    type: string
  - name: targetTag
    type: string
  - name: azureServiceConnection
    type: string
  - name: scannerName          # just a label shown in the pipeline logs
    type: string
    default: 'scanner'
  - name: scannerInstall       # command to install the tool (leave empty if not needed)
    type: string
    default: ''
  - name: scannerCommand       # the scan command; use $IMAGE for the image name
    type: string

steps:
  - script: docker pull ${{ parameters.sourceImage }}
    displayName: Pull image

  - ${{ if ne(parameters.scannerInstall, '') }}:
    - script: ${{ parameters.scannerInstall }}
      displayName: Install ${{ parameters.scannerName }}

  - script: ${{ parameters.scannerCommand }}
    displayName: Scan with ${{ parameters.scannerName }}
    env:
      IMAGE: ${{ parameters.sourceImage }}

  - task: AzureCLI@2
    displayName: Push to ACR
    inputs:
      azureSubscription: ${{ parameters.azureServiceConnection }}
      scriptType: bash
      scriptLocation: inlineScript
      inlineScript: |
        az acr login --name ${{ parameters.acrName }}
        docker tag ${{ parameters.sourceImage }} ${{ parameters.acrName }}.azurecr.io/${{ parameters.targetRepo }}:${{ parameters.targetTag }}
        docker push ${{ parameters.acrName }}.azurecr.io/${{ parameters.targetRepo }}:${{ parameters.targetTag }}

File 2: pipeline using it with Trivy

yaml
trigger: none
pool:
  vmImage: ubuntu-latest

steps:
  - template: templates/scan-and-push-generic.yml
    parameters:
      sourceImage: 'docker.io/library/nginx:1.27-alpine'
      acrName: 'myregistry'
      targetRepo: 'nginx'
      targetTag: '1.27-alpine'
      azureServiceConnection: 'my-azure-service-connection'
      scannerName: 'Trivy'
      scannerInstall: 'curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sudo sh -s -- -b /usr/local/bin'
      scannerCommand: 'trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $IMAGE'

Same pipeline, but with Grype: only the last three lines change:

yaml
      scannerName: 'Grype'
      scannerInstall: 'curl -sSfL https://raw.githubusercontent.com/anchore/grype/main/install.sh | sudo sh -s -- -b /usr/local/bin'
      scannerCommand: 'grype $IMAGE --fail-on high'

Snyk works too, but needs an account token stored as a secret pipeline variable:

yaml
      scannerName: 'Snyk'
      scannerInstall: 'npm install -g snyk'
      scannerCommand: 'snyk container test $IMAGE --severity-threshold=high'

Add SNYK_TOKEN as a secret variable and map it into the scan step's env, since the template above doesn't pass it automatically. I can add that option if you go this route.
