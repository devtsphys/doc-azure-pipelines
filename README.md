# Azure Pipelines Reference Card

## Table of Contents

1. [Basic Structure](#basic-structure)
1. [Pipeline Types](#pipeline-types)
1. [Core Components](#core-components)
1. [Triggers](#triggers)
1. [Variables](#variables)
1. [Jobs & Stages](#jobs--stages)
1. [Tasks & Steps](#tasks--steps)
1. [Templates](#templates)
1. [Conditions & Expressions](#conditions--expressions)
1. [Deployment Strategies](#deployment-strategies)
1. [Complete Methods Reference](#complete-methods-reference)

-----

## Basic Structure

### Classic YAML Pipeline

```yaml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: TaskName@Version
    inputs:
      parameter: value
```

### Multi-Stage Pipeline

```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: echo Building...
  
  - stage: Deploy
    dependsOn: Build
    jobs:
      - deployment: DeployJob
        environment: production
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo Deploying...
```

-----

## Pipeline Types

|Type                  |File                 |Use Case                |
|----------------------|---------------------|------------------------|
|**Classic**           |`azure-pipelines.yml`|Standard CI/CD          |
|**Multi-Stage**       |`azure-pipelines.yml`|Complex deployments     |
|**Resources Pipeline**|Referenced YAML      |Reusable workflows      |
|**Classic UI**        |Web-based            |Visual pipeline designer|

-----

## Core Components

### 1. Trigger Configuration

**Branch Triggers**

```yaml
trigger:
  branches:
    include:
      - main
      - develop
      - release/*
    exclude:
      - hotfix/*
  paths:
    include:
      - src/*
    exclude:
      - docs/*
```

**PR Triggers**

```yaml
pr:
  branches:
    include:
      - main
  paths:
    exclude:
      - README.md
```

**Scheduled Triggers**

```yaml
schedules:
  - cron: "0 0 * * *"
    displayName: Daily midnight build
    branches:
      include:
        - main
    always: true
```

**Pipeline Triggers**

```yaml
resources:
  pipelines:
    - pipeline: upstream
      source: ProjectName.PipelineName
      trigger:
        branches:
          include:
            - main
```

### 2. Pool & Agent Configuration

```yaml
pool:
  vmImage: 'ubuntu-latest'
  # Options: ubuntu-latest, windows-latest, macOS-latest

# Self-hosted agent pool
pool:
  name: 'MyAgentPool'
  demands:
    - agent.os -equals Linux
    - npm
```

**Matrix Strategy**

```yaml
strategy:
  matrix:
    Python37:
      python.version: '3.7'
    Python38:
      python.version: '3.8'
    Python39:
      python.version: '3.9'
  maxParallel: 3
```

-----

## Triggers

### Complete Trigger Types

|Trigger Type  |Syntax                |Description                     |
|--------------|----------------------|--------------------------------|
|**CI Trigger**|`trigger:`            |Continuous integration on commit|
|**PR Trigger**|`pr:`                 |Pull request validation         |
|**Scheduled** |`schedules:`          |Time-based triggers (cron)      |
|**Pipeline**  |`resources.pipelines` |Triggered by another pipeline   |
|**Container** |`resources.containers`|Container image updates         |
|**Webhook**   |`resources.webhooks`  |External webhook triggers       |
|**Manual**    |`trigger: none`       |Manual execution only           |

**Disable Automatic Triggers**

```yaml
trigger: none
pr: none
```

-----

## Variables

### Variable Declaration Methods

**1. Pipeline-Level Variables**

```yaml
variables:
  buildConfiguration: 'Release'
  vmImage: 'ubuntu-latest'
```

**2. Variable Groups**

```yaml
variables:
  - group: 'MyVariableGroup'
  - name: customVar
    value: 'myValue'
```

**3. Runtime Variables**

```yaml
steps:
  - bash: echo "##vso[task.setvariable variable=myVar]myValue"
  - bash: echo $(myVar)
```

**4. Output Variables**

```yaml
steps:
  - bash: echo "##vso[task.setvariable variable=myOutputVar;isOutput=true]outputValue"
    name: setOutputVar
  
  - bash: echo $(setOutputVar.myOutputVar)
```

**5. Multi-Job Output Variables**

```yaml
jobs:
  - job: A
    steps:
      - bash: echo "##vso[task.setvariable variable=myVar;isOutput=true]value"
        name: setVar
  
  - job: B
    dependsOn: A
    variables:
      varFromA: $[ dependencies.A.outputs['setVar.myVar'] ]
    steps:
      - bash: echo $(varFromA)
```

### Predefined Variables

|Variable                           |Description                     |
|-----------------------------------|--------------------------------|
|`$(Build.SourceBranch)`            |Source branch (refs/heads/main) |
|`$(Build.BuildId)`                 |Unique build identifier         |
|`$(Build.BuildNumber)`             |Build number (can be customized)|
|`$(Build.SourceVersion)`           |Commit SHA                      |
|`$(Agent.BuildDirectory)`          |Working directory               |
|`$(System.DefaultWorkingDirectory)`|Repository root                 |
|`$(Pipeline.Workspace)`            |Workspace for artifacts         |
|`$(Build.ArtifactStagingDirectory)`|Staging directory               |

-----

## Jobs & Stages

### Job Types

**1. Standard Job**

```yaml
jobs:
  - job: MyJob
    displayName: 'My Build Job'
    pool:
      vmImage: 'ubuntu-latest'
    steps:
      - script: echo Hello
```

**2. Deployment Job**

```yaml
jobs:
  - deployment: DeployWeb
    displayName: 'Deploy to Web App'
    environment: production
    strategy:
      runOnce:
        deploy:
          steps:
            - download: current
              artifact: webapp
            - task: AzureWebApp@1
```

**3. Container Job**

```yaml
jobs:
  - job: Container
    container:
      image: node:16
      options: --cpus 2
    steps:
      - script: node --version
```

### Stage Configuration

```yaml
stages:
  - stage: Build
    displayName: 'Build Stage'
    condition: succeeded()
    jobs:
      - job: BuildJob
        steps:
          - script: echo Building
  
  - stage: Test
    dependsOn: Build
    condition: succeeded()
    jobs:
      - job: TestJob
        steps:
          - script: echo Testing
  
  - stage: Deploy
    dependsOn: 
      - Build
      - Test
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployJob
        environment: production
```

-----

## Tasks & Steps

### Step Types

|Step Type     |Purpose            |Example                                     |
|--------------|-------------------|--------------------------------------------|
|**script**    |Inline shell script|`script: echo Hello`                        |
|**bash**      |Bash script        |`bash: echo Hello`                          |
|**pwsh**      |PowerShell Core    |`pwsh: Write-Host Hello`                    |
|**powershell**|Windows PowerShell |`powershell: Write-Host Hello`              |
|**task**      |Predefined task    |`task: CmdLine@2`                           |
|**checkout**  |Repository checkout|`checkout: self`                            |
|**download**  |Download artifacts |`download: current`                         |
|**publish**   |Publish artifacts  |`publish: $(Build.ArtifactStagingDirectory)`|

### Common Tasks Reference

**1. Checkout**

```yaml
steps:
  - checkout: self
    clean: true
    fetchDepth: 0
    persistCredentials: true
```

**2. Script Execution**

```yaml
steps:
  - script: |
      echo "Multi-line script"
      npm install
      npm run build
    displayName: 'Build Application'
    workingDirectory: $(System.DefaultWorkingDirectory)
```

**3. Copy Files**

```yaml
steps:
  - task: CopyFiles@2
    inputs:
      SourceFolder: '$(Build.SourcesDirectory)'
      Contents: '**/*.js'
      TargetFolder: '$(Build.ArtifactStagingDirectory)'
```

**4. Publish Artifacts**

```yaml
steps:
  - task: PublishBuildArtifacts@1
    inputs:
      PathtoPublish: '$(Build.ArtifactStagingDirectory)'
      ArtifactName: 'drop'
      publishLocation: 'Container'
```

**5. Download Artifacts**

```yaml
steps:
  - download: current
    artifact: drop
  
  - task: DownloadPipelineArtifact@2
    inputs:
      buildType: 'specific'
      project: 'MyProject'
      pipeline: 'PipelineId'
      artifactName: 'drop'
```

-----

## Templates

### Template Types

**1. Step Template** (`steps-template.yml`)

```yaml
parameters:
  - name: buildConfiguration
    type: string
    default: 'Release'

steps:
  - script: echo Building ${{ parameters.buildConfiguration }}
  - script: dotnet build --configuration ${{ parameters.buildConfiguration }}
```

**Usage:**

```yaml
steps:
  - template: steps-template.yml
    parameters:
      buildConfiguration: 'Debug'
```

**2. Job Template** (`job-template.yml`)

```yaml
parameters:
  - name: jobName
    type: string
  - name: vmImage
    type: string
    default: 'ubuntu-latest'

jobs:
  - job: ${{ parameters.jobName }}
    pool:
      vmImage: ${{ parameters.vmImage }}
    steps:
      - script: echo Running job ${{ parameters.jobName }}
```

**3. Stage Template** (`stage-template.yml`)

```yaml
parameters:
  - name: stageName
    type: string
  - name: environment
    type: string

stages:
  - stage: ${{ parameters.stageName }}
    jobs:
      - deployment: Deploy
        environment: ${{ parameters.environment }}
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo Deploying to ${{ parameters.environment }}
```

**4. Variable Template** (`variables.yml`)

```yaml
variables:
  - name: buildConfiguration
    value: 'Release'
  - name: nodeVersion
    value: '16.x'
```

**Usage:**

```yaml
variables:
  - template: variables.yml

steps:
  - script: echo $(buildConfiguration)
```

### Template Expressions

```yaml
# Conditional insertion
${{ if eq(parameters.runTests, true) }}:
  - script: npm test

# Iteration
${{ each env in parameters.environments }}:
  - stage: Deploy_${{ env }}
    jobs:
      - deployment: Deploy
        environment: ${{ env }}

# Object iteration
parameters:
  - name: configs
    type: object
    default:
      debug: '-g'
      release: '-O2'

${{ each config in parameters.configs }}:
  - script: gcc ${{ config.value }} main.c
    displayName: Build ${{ config.key }}
```

-----

## Conditions & Expressions

### Condition Types

|Syntax                          |When to Use                        |
|--------------------------------|-----------------------------------|
|`condition: succeeded()`        |Default, runs if previous succeeded|
|`condition: failed()`           |Runs only if previous failed       |
|`condition: always()`           |Always runs regardless of status   |
|`condition: succeededOrFailed()`|Runs unless cancelled              |
|`condition: cancelled()`        |Runs only if cancelled             |

### Complex Conditions

```yaml
# AND condition
condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))

# OR condition
condition: or(eq(variables.isMain, true), eq(variables.isDevelop, true))

# NOT condition
condition: not(eq(variables['Build.Reason'], 'PullRequest'))

# Combined
condition: |
  and(
    succeeded(),
    or(
      eq(variables['Build.SourceBranch'], 'refs/heads/main'),
      startsWith(variables['Build.SourceBranch'], 'refs/heads/release/')
    ),
    ne(variables['Build.Reason'], 'PullRequest')
  )
```

### Expression Functions

|Function      |Example                                             |Description       |
|--------------|----------------------------------------------------|------------------|
|`eq()`        |`eq(variables.env, 'prod')`                         |Equals            |
|`ne()`        |`ne(variables.env, 'dev')`                          |Not equals        |
|`and()`       |`and(succeeded(), condition)`                       |Logical AND       |
|`or()`        |`or(failed(), condition)`                           |Logical OR        |
|`not()`       |`not(cancelled())`                                  |Logical NOT       |
|`contains()`  |`contains(variables.branch, 'feature')`             |String contains   |
|`startsWith()`|`startsWith(variables.branch, 'refs/heads/release')`|String starts with|
|`endsWith()`  |`endsWith(variables.file, '.yml')`                  |String ends with  |
|`in()`        |`in(variables.env, 'dev', 'test')`                  |Value in list     |
|`notIn()`     |`notIn(variables.env, 'prod')`                      |Value not in list |

-----

## Deployment Strategies

### 1. RunOnce Strategy

```yaml
strategy:
  runOnce:
    preDeploy:
      steps:
        - script: echo Pre-deployment
    deploy:
      steps:
        - script: echo Deploying
    routeTraffic:
      steps:
        - script: echo Routing traffic
    postRouteTraffic:
      steps:
        - script: echo Post-routing
    on:
      failure:
        steps:
          - script: echo Cleanup on failure
      success:
        steps:
          - script: echo Success actions
```

### 2. Rolling Strategy

```yaml
strategy:
  rolling:
    maxParallel: 2
    preDeploy:
      steps:
        - script: echo Pre-deploy
    deploy:
      steps:
        - script: echo Deploy to batch
    postRouteTraffic:
      steps:
        - script: echo Health check
```

### 3. Canary Strategy

```yaml
strategy:
  canary:
    increments: [10, 20, 50, 100]
    preDeploy:
      steps:
        - script: echo Preparing canary
    deploy:
      steps:
        - script: echo Deploy canary
    routeTraffic:
      steps:
        - script: echo Route $(strategy.increment)% traffic
    postRouteTraffic:
      steps:
        - script: echo Monitor canary
    on:
      failure:
        steps:
          - script: echo Rollback canary
```

### 4. Blue-Green Strategy

```yaml
# Custom implementation
jobs:
  - deployment: DeployGreen
    environment: production-green
    strategy:
      runOnce:
        deploy:
          steps:
            - script: echo Deploy to green slot
  
  - job: ValidateGreen
    dependsOn: DeployGreen
    steps:
      - script: echo Run smoke tests
  
  - deployment: SwapSlots
    dependsOn: ValidateGreen
    environment: production
    strategy:
      runOnce:
        deploy:
          steps:
            - script: echo Swap blue and green
```

-----

## Complete Methods Reference

### Pipeline Configuration Methods

|Method/Property|Scope             |Description               |Example                             |
|---------------|------------------|--------------------------|------------------------------------|
|`name`         |Pipeline          |Custom build number format|`name: $(Date:yyyyMMdd)$(Rev:.r)`   |
|`trigger`      |Pipeline          |CI trigger configuration  |`trigger: [main, develop]`          |
|`pr`           |Pipeline          |PR trigger configuration  |`pr: none`                          |
|`schedules`    |Pipeline          |Scheduled triggers        |`schedules: [cron: "0 0 * * *"]`    |
|`resources`    |Pipeline          |External resources        |`resources.repositories`            |
|`variables`    |Pipeline/Stage/Job|Variable declarations     |`variables: [name: var, value: val]`|
|`stages`       |Pipeline          |Stage definitions         |`stages: [- stage: Build]`          |
|`jobs`         |Stage             |Job definitions           |`jobs: [- job: BuildJob]`           |
|`steps`        |Job               |Step definitions          |`steps: [- script: echo hi]`        |
|`pool`         |Pipeline/Job      |Agent pool selection      |`pool: {vmImage: ubuntu-latest}`    |
|`lockBehavior` |Stage/Job         |Resource locking behavior |`lockBehavior: sequential`          |
|`workspace`    |Job               |Workspace cleanup         |`workspace: {clean: all}`           |

### Job Configuration Methods

|Method/Property         |Description              |Example                                  |
|------------------------|-------------------------|-----------------------------------------|
|`job`                   |Standard job identifier  |`job: BuildJob`                          |
|`deployment`            |Deployment job identifier|`deployment: DeployJob`                  |
|`displayName`           |Human-readable name      |`displayName: 'Build Application'`       |
|`dependsOn`             |Job dependencies         |`dependsOn: [BuildJob, TestJob]`         |
|`condition`             |Execution condition      |`condition: succeeded()`                 |
|`continueOnError`       |Continue on failure      |`continueOnError: true`                  |
|`timeoutInMinutes`      |Job timeout              |`timeoutInMinutes: 120`                  |
|`cancelTimeoutInMinutes`|Cancel grace period      |`cancelTimeoutInMinutes: 5`              |
|`strategy`              |Execution strategy       |`strategy: {matrix: {}, parallel: 2}`    |
|`container`             |Container specification  |`container: {image: ubuntu:20.04}`       |
|`services`              |Service containers       |`services: {postgres: {image: postgres}}`|
|`environment`           |Deployment environment   |`environment: production`                |

### Step Configuration Methods

|Method/Property          |Description          |Example                                              |
|-------------------------|---------------------|-----------------------------------------------------|
|`script`                 |Inline script        |`script: echo Hello`                                 |
|`bash`                   |Bash script          |`bash: | <multi-line>`                               |
|`pwsh`                   |PowerShell Core      |`pwsh: Write-Host Hello`                             |
|`powershell`             |Windows PowerShell   |`powershell: Write-Host Hello`                       |
|`task`                   |Task reference       |`task: VSBuild@1`                                    |
|`checkout`               |Checkout code        |`checkout: self`                                     |
|`download`               |Download artifacts   |`download: current`                                  |
|`downloadBuild`          |Download from build  |`downloadBuild: specificBuild`                       |
|`publish`                |Publish artifacts    |`publish: $(Build.ArtifactStagingDirectory)`         |
|`template`               |Template reference   |`template: template.yml`                             |
|`displayName`            |Step display name    |`displayName: 'Build Step'`                          |
|`name`                   |Step identifier      |`name: buildStep`                                    |
|`condition`              |Step condition       |`condition: succeeded()`                             |
|`continueOnError`        |Continue on error    |`continueOnError: true`                              |
|`enabled`                |Step enabled state   |`enabled: true`                                      |
|`timeoutInMinutes`       |Step timeout         |`timeoutInMinutes: 10`                               |
|`env`                    |Environment variables|`env: {VAR: value}`                                  |
|`workingDirectory`       |Working directory    |`workingDirectory: $(System.DefaultWorkingDirectory)`|
|`retryCountOnTaskFailure`|Retry count          |`retryCountOnTaskFailure: 3`                         |

### Variable Methods

|Method            |Description         |Example                                                |
|------------------|--------------------|-------------------------------------------------------|
|`variables`       |Declare variables   |`variables: [buildConfig: Release]`                    |
|`group`           |Variable group      |`- group: MyVariableGroup`                             |
|`name/value`      |Named variable      |`- name: var, value: val`                              |
|`task.setvariable`|Set runtime variable|`##vso[task.setvariable variable=x]value`              |
|`isOutput`        |Output variable flag|`##vso[task.setvariable variable=x;isOutput=true]val`  |
|`isSecret`        |Secret variable flag|`##vso[task.setvariable variable=x;isSecret=true]val`  |
|`isReadOnly`      |Read-only variable  |`##vso[task.setvariable variable=x;isReadOnly=true]val`|

### Resource Methods

|Resource Type |Description          |Example                                    |
|--------------|---------------------|-------------------------------------------|
|`repositories`|External repositories|`resources.repositories: [repo: self]`     |
|`containers`  |Container images     |`resources.containers: [container: ubuntu]`|
|`pipelines`   |Pipeline resources   |`resources.pipelines: [pipeline: upstream]`|
|`builds`      |Classic build        |`resources.builds: [build: classic]`       |
|`packages`    |Package resources    |`resources.packages: [package: npm]`       |
|`webhooks`    |Webhook resources    |`resources.webhooks: [webhook: external]`  |

-----

## Advanced Techniques

### 1. Multi-Repo Checkout

```yaml
resources:
  repositories:
    - repository: tools
      type: git
      name: MyProject/Tools
    - repository: shared
      type: github
      endpoint: GitHubConnection
      name: org/shared-lib

steps:
  - checkout: self
  - checkout: tools
  - checkout: shared
```

### 2. Service Connections

```yaml
steps:
  - task: AzureCLI@2
    inputs:
      azureSubscription: 'MyAzureConnection'
      scriptType: 'bash'
      scriptLocation: 'inlineScript'
      inlineScript: |
        az account show
```

### 3. Artifact Management

```yaml
# Publish multiple artifacts
steps:
  - publish: $(Build.SourcesDirectory)/bin
    artifact: binaries
  
  - publish: $(Build.SourcesDirectory)/docs
    artifact: documentation

# Download from specific pipeline
- download: upstream
  artifact: drop
  patterns: '**/*.dll'
```

### 4. Matrix and Parallel Execution

```yaml
strategy:
  matrix:
    Linux:
      imageName: 'ubuntu-latest'
      platform: 'linux'
    Windows:
      imageName: 'windows-latest'
      platform: 'windows'
    macOS:
      imageName: 'macOS-latest'
      platform: 'darwin'
  maxParallel: 3

pool:
  vmImage: $(imageName)

steps:
  - script: echo Building for $(platform)
```

### 5. Approval Gates

```yaml
stages:
  - stage: Deploy
    jobs:
      - deployment: DeployProd
        environment: production  # Configure approvals in environment settings
        strategy:
          runOnce:
            deploy:
              steps:
                - script: echo Deploying after approval
```

### 6. Service Containers

```yaml
resources:
  containers:
    - container: postgres
      image: postgres:13
      ports:
        - 5432:5432
      env:
        POSTGRES_PASSWORD: password

jobs:
  - job: Test
    services:
      postgres: postgres
    steps:
      - script: |
          psql -h localhost -U postgres -c "SELECT 1"
```

### 7. Container Jobs

```yaml
resources:
  containers:
    - container: buildenv
      image: node:16-alpine
      options: --user root

jobs:
  - job: Build
    container: buildenv
    steps:
      - script: |
          node --version
          npm install
          npm run build
```

### 8. Demands and Capabilities

```yaml
pool:
  name: MyAgentPool
  demands:
    - Agent.OS -equals Linux
    - npm
    - node.js
    - docker
    - java
```

### 9. Logging Commands

```yaml
steps:
  - bash: |
      echo "##vso[task.setvariable variable=myVar]myValue"
      echo "##vso[task.complete result=Succeeded;]Task completed"
      echo "##vso[task.logissue type=warning]This is a warning"
      echo "##vso[task.logissue type=error]This is an error"
      echo "##vso[build.updatebuildnumber]1.0.$(Build.BuildId)"
      echo "##vso[build.addbuildtag]production"
```

### 10. Caching

```yaml
variables:
  npm_config_cache: $(Pipeline.Workspace)/.npm

steps:
  - task: Cache@2
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      restoreKeys: |
        npm | "$(Agent.OS)"
      path: $(npm_config_cache)
    displayName: Cache npm
  
  - script: npm ci
```

-----

## Complete Example: Production Pipeline

```yaml
name: $(Date:yyyyMMdd)$(Rev:.r)

trigger:
  branches:
    include:
      - main
      - release/*
  paths:
    exclude:
      - docs/*
      - README.md

pr:
  branches:
    include:
      - main

variables:
  - group: prod-variables
  - name: buildConfiguration
    value: 'Release'
  - name: vmImage
    value: 'ubuntu-latest'

stages:
  - stage: Build
    displayName: 'Build Stage'
    jobs:
      - job: BuildJob
        displayName: 'Build Application'
        pool:
          vmImage: $(vmImage)
        steps:
          - checkout: self
            clean: true
            fetchDepth: 1
          
          - task: UseDotNet@2
            displayName: 'Install .NET SDK'
            inputs:
              packageType: 'sdk'
              version: '8.x'
          
          - task: Cache@2
            displayName: 'Cache NuGet packages'
            inputs:
              key: 'nuget | "$(Agent.OS)" | **/packages.lock.json'
              path: $(NUGET_PACKAGES)
          
          - script: |
              dotnet restore
              dotnet build --configuration $(buildConfiguration) --no-restore
              dotnet test --configuration $(buildConfiguration) --no-build --logger trx
            displayName: 'Restore, Build, and Test'
          
          - task: PublishTestResults@2
            condition: succeededOrFailed()
            inputs:
              testResultsFormat: 'VSTest'
              testResultsFiles: '**/*.trx'
          
          - task: DotNetCoreCLI@2
            displayName: 'Publish Application'
            inputs:
              command: 'publish'
              publishWebProjects: true
              arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'
          
          - publish: $(Build.ArtifactStagingDirectory)
            artifact: drop
            displayName: 'Publish Artifacts'

  - stage: DeployDev
    displayName: 'Deploy to Dev'
    dependsOn: Build
    condition: succeeded()
    jobs:
      - deployment: DeployDev
        displayName: 'Deploy to Development'
        environment: development
        pool:
          vmImage: $(vmImage)
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: drop
                
                - task: AzureWebApp@1
                  displayName: 'Deploy to Azure Web App'
                  inputs:
                    azureSubscription: 'AzureServiceConnection'
                    appType: 'webAppLinux'
                    appName: 'myapp-dev'
                    package: '$(Pipeline.Workspace)/drop/**/*.zip'

  - stage: DeployProd
    displayName: 'Deploy to Production'
    dependsOn: DeployDev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployProd
        displayName: 'Deploy to Production'
        environment: production
        pool:
          vmImage: $(vmImage)
        strategy:
          canary:
            increments: [10, 25, 50, 100]
            deploy:
              steps:
                - download: current
                  artifact: drop
                
                - task: AzureWebApp@1
                  displayName: 'Deploy to Azure Web App'
                  inputs:
                    azureSubscription: 'AzureServiceConnection'
                    appType: 'webAppLinux'
                    appName: 'myapp-prod'
                    package: '$(Pipeline.Workspace)/drop/**/*.zip'
                    deploymentMethod: 'zipDeploy'
```

-----

## Best Practices

1. **Use templates** for reusable pipeline components
1. **Implement caching** for dependencies to speed up builds
1. **Use variable groups** for sensitive data and environment-specific values
1. **Enable parallel execution** where possible with matrix strategies
1. **Implement proper error handling** with conditions and continueOnError
1. **Use deployment jobs** for deployments to leverage environment features
1. **Set timeouts** to prevent hanging jobs
1. **Use output variables** to pass data between jobs
1. **Implement approval gates** for production deployments
1. **Version your pipeline YAML** alongside your code
1. **Use service connections** instead of hardcoded credentials
1. **Implement proper logging** with logging commands for debugging
1. **Use artifacts** efficiently by publishing only what’s needed
1. **Implement health checks** in deployment strategies
1. **Use conditions wisely** to control pipeline flow

-----

## Troubleshooting Tips

- **Check agent logs** for detailed error information
- **Verify service connections** are properly configured
- **Validate YAML syntax** using the pipeline editor
- **Check variable values** with echo statements
- **Review conditions** that might be preventing execution
- **Verify pool availability** and agent capabilities
- **Check artifact paths** and ensure they exist
- **Review permissions** for environments and service connections
- **Use debug mode** by setting `system.debug: true` variable
- **Check for typos** in variable names and task inputs