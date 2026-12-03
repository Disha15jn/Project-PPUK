trigger: none

pool:
  name: 'YOUR-SELF-HOSTED-POOL'     # <-- change: the pool inside your VNet

variables:
  sourceImage: 'docker.io/library/nginx'
  imageTag: '1.27-alpine'
  acrName: 'youracrname'            # <-- change: without .azurecr.io
  targetRepo: 'nginx'
  azureServiceConnection: 'your-service-connection'   # <-- change

steps:
  # Check the agent can see the ACR privately (should show a 10.x.x.x style IP)
  - script: |
      nslookup $(acrName).azurecr.io
      docker --version
    displayName: Check ACR DNS and Docker

  - script: docker pull $(sourceImage):$(imageTag)
    displayName: Pull image from Docker Hub

  - script: |
      mkdir -p $(Agent.TempDirectory)/bin
      curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | sh -s -- -b $(Agent.TempDirectory)/bin
      $(Agent.TempDirectory)/bin/trivy --version
    displayName: Install Trivy

  # Full report, never fails the pipeline
  - script: |
      $(Agent.TempDirectory)/bin/trivy image --format json --output $(Build.ArtifactStagingDirectory)/trivy-report.json $(sourceImage):$(imageTag)
    displayName: Generate scan report

  - task: PublishBuildArtifacts@1
    displayName: Save scan report
    condition: always()
    inputs:
      PathtoPublish: $(Build.ArtifactStagingDirectory)/trivy-report.json
      ArtifactName: trivy-report

  # The gate: fails the pipeline on HIGH/CRITICAL, so the push never runs
  - script: |
      $(Agent.TempDirectory)/bin/trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 $(sourceImage):$(imageTag)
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
