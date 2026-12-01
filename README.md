# .github

Driver and Vehicle Standards Agency - Shared resources for all teams.

This repository contains shared templates and actions for use throughout the DVSA. 

> hint: As this README.md is quite large use the [github table of contents](https://github.blog/changelog/2021-04-13-table-of-contents-support-in-markdown-files/) feature to navigate

## Versioning

This repository follows [Semantic Versioning](https://semver.org/) and uses automated releases via [release-please](https://github.com/googleapis/release-please).

**Current Version:** 5.0.11

### Using Versioned Workflows

When referencing workflows from this repository, you can choose different versioning strategies based on your stability requirements:

```yaml
# Recommended: Pin to major version (automatically receives patch and minor updates)
uses: dvsa/.github/.github/workflows/nodejs-test.yaml@v7

# Conservative: Pin to minor version (automatically receives patch updates only)
uses: dvsa/.github/.github/workflows/nodejs-test.yaml@v7.0

# Most conservative: Pin to exact version (no automatic updates)
uses: dvsa/.github/.github/workflows/nodejs-test.yaml@v7.0.0

# Not recommended: Use main branch (may contain breaking changes)
uses: dvsa/.github/.github/workflows/nodejs-test.yaml@main
```

**Recommendation:** For production workflows, pin to the major version (`@v7`) to automatically receive bug fixes and new features while avoiding breaking changes. For maximum stability during critical periods, use an exact version and update manually.

### Version Bumping

Releases are automated based on [Conventional Commits](https://www.conventionalcommits.org/):

| Commit Type                    | Version Bump              | Example                        |
|--------------------------------|---------------------------|--------------------------------|
| `docs:`, `chore:`, etc.        | **Patch** (6.0.0 → 6.0.1) | Non-code changes               |
| `fix:`                         | **Patch** (6.0.0 → 6.0.1) | Bug fix in existing action     |
| `feat:`                        | **Minor** (6.0.0 → 6.1.0) | New action or workflow feature |
| `feat!:` or `BREAKING CHANGE:` | **Major** (6.0.0 → 7.0.0) | Breaking API change            |

### Release Process

Releases are fully automated:

1. **Developers** merge PRs to `main` using conventional commit messages
2. **Release-Please bot** opens/updates a release PR with:
   - Updated `CHANGELOG.md`
   - Version bump
   - Comprehensive release notes
3. **Maintainers** review and merge the release PR
4. **Automation** creates:
   - GitHub Release (e.g., `v6.0.0`)
   - Git tags: `v6.0.0`, `v6.0`, and `v6`

### Viewing Changes

- **Releases:** See all releases at https://github.com/dvsa/.github/releases
- **Changelog:** View [CHANGELOG.md](CHANGELOG.md) for detailed change history
- **Commits:** Compare versions using Git: `git log v5..v6`


## Actions

Github Actions are used to automate tasks within the repository. Here is a list of Github Actions that are used in the recalls-infra repository.

## aws-auth

Action to provide ability to authenticate against AWS account

[AWS Authentication](.github/actions/aws-auth/README.md)
/recalls-infra/.github/actions/aws-auth/README.md

## aws-cli

Action to provide ability to run AWS CLI commands

[AWS CLI](.github/actions/aws-cli/README.md)

## aws-waf-access

Action to provide ability to add/remove IP addresses from AWS WAF ACL

[AWS-WAF Access](.github/actions/aws-waf-access/README.md)

## commitlint

Action to validate pull request titles against Conventional Commits.

[Commitlint](.github/actions/commitlint/README.md)

## gatling-job-summary

Action to provide ability to get the summary of a Gatling job

[Gatling Job Summary](.github/actions/gatling-job-summary/README.md)


## get-vol-app-version

Action to generate a VOL app version based on tag/commit  

[Get VOL App Version Summary](.github/actions/get-vol-app-version/README.md)

## display-jest-test-summary

Action to display summary of jest tests on Github summary

[Display Jest Test Summary](/.github/.github/actions/display-jest-test-summary/README.md)

## java-config

Action to provide ability to configure Java

[Java Config](.github/actions/java-config/README.md)

## surefire-report-summary

Action to produce a test report summary

[Surefire Report Summary](.github/actions/surefire-report-summary/README.md)

## terraform-action

Action to provide ability to run Terraform commands

[Terraform Actions](.github/actions/terraform-action/README.md)

## terraform-fmt

Action to provide ability to run Terraform fmt command

[Terraform Fmt](.github/actions/terraform-fmt/README.md)

## terraform-workspace

Action to provide ability to run Terraform workspace commands

[Terraform Workspace](.github/actions/terraform-workspace/README.md)

## update-pull request

Action to provide ability to update a pull request

[Update Pull Request](.github/actions/update-pr/README.md)

## Starter Workflow

Starter workflows are in the [workflow-templates](workflow-templates/ci.yaml) directory.

The workflow expects a Snyk token to be available. You may need to contact the organisation administrators to enable this.

Uploading to an s3 bucket requires AWS permissions and the relevant token to be stored in the repository environment secrets. See [here](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) for creating environments and adding secrets.

Publishing to NPM requires permissions and the relevant token to be stored in the repository environment secrets. See [here](https://docs.github.com/en/actions/publishing-packages/publishing-nodejs-packages) for more information about publishing Node.JS packages with Github Actions. When creating your token at npmjs.com, you must ensure it is created as an 'Automation' token - 'Publish' tokens require 2FA which is not suitable for automation.

## The NodeJS `ci.yaml` workflow has the following steps

1. Lint
    - optional argument:
        - `max-warnings`: Sets how many warnings are allowed. Only applies when not using Biome. No default value.
        - `node-version`: Defines the version of NodeJS used for actions/install-deps. Defaults to the version in the project's `.nvmrc`, or `latest` if there isn't one. Pass `latest` to use the newest Node even when there is an `.nvmrc`.
        - `npm-version`: Defines the version of NPM that is used for actions/install-deps. Default is `latest`.
        - `biome`: Boolean flag to indicate if Biome linter is being used. Default is `false`.
1. Test
    - optional argument:
        - `test-command`: Sets the command used during the Test step. Default is `npm run test`.
        - `node-version`: Defines the version of NodeJS used for actions/install-deps. Defaults to the version in the project's `.nvmrc`, or `latest` if there isn't one. Pass `latest` to use the newest Node even when there is an `.nvmrc`.
        - `npm-version`: Defines the version of NPM that is used for actions/install-deps. Default is `latest`.
1. Security
    - required secret `SNYK_TOKEN` requires the organization or repo Snyk token secret
    - optional argument `args` allows passing in any extra args to the Snyk command. Note, the default behavior is to test all projects including all dev dependencies. If you don't want to test dev dependencies, pass in args: `--all-projects` to override the default args.
    
1. Build
    - required arguments:
        - `artifact-name`: The name of the archive to store.
    - optional arguments:
        - `upload-artifact`: If true the build archive will be stored in github. Defaults to `false` if the archive doesn't need to be saved. Must be true if upload to s3 is required.
        - `build-folder`: The location of the build file. This is usually configured in the package.json or webpack config. Defaults to `dist`.
        - `build-folder-path`: If only a subset of directories want to be saved provide the path to those files. For example `dist/artifact`. Defaults to `dist`.
        - `retention-days`: How many days to save the archive for if it's stored. (upload-artifact: `true`). Default is `7` days.
        - `build-command`: The command to run to build the project. Defaults to `npm run package`.
        - `node-version`: Defines the version of NodeJS used for actions/install-deps. Defaults to the version in the project's `.nvmrc`, or `latest` if there isn't one. Pass `latest` to use the newest Node even when there is an `.nvmrc`.
        - `npm-version`: Defines the version of NPM that is used for actions/install-deps. Default is `latest`.
1. Upload to s3

    Workflow downloads the archive created from the build workflow and pushes it to s3 with the commit id as a tag. Default only running on master branch. See examples before for more information.

    - required arguments:
        - `environment`: This is used for ensuring the correct secrets are being used.
        - `short-commit`: The short commit ID of the related commit, which is tagged to the object in S3.
        - `artifact`: The name of the archive from the build step. For example, `package.zip`.
        - `bucket-key`: The file name and path in s3 where the object should be uploaded to. See [s3 docs](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object.html).
    - optional arguments:
        - `build-folder`: The name of the folder where the archive zip is located. For example `dist`. This is used to download the archive that was uploaded during the build step. Defaults to `dist`.
        - `optional-tags`: Additional tags to be applied to the object. These must be in URL query form, for example `Key1=Value1`. Multiple tags MUST be joined with an &, for example `Key1=Value1&Key2=Value2`. See put-object tagging [documentation](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object.html) for more information.
    - secrets:
        - `AWS_ACCOUNT`: the account number for the aws environment the archive is to be uploaded to.
        - `AWS_REGION`: the account region for the aws environment the archive is to be upgraded to. It's easier to maintain if this is only set in one place.
        - `BUCKET_NAME`: The name of the bucket the archive is being uploaded to.
        - `AWS_ROLE_TO_ASSUME_ARN`: The ARN for the role assume when uploading the archive to S3.
1. Update Lambda Function Code

    Workflow to update the Lambda on AWS to use the newly updated code from S3.

    - required arguments:
        - `environment`: This is used for ensuring the correct secrets are being used.
        - `lambda-function-name`: The name of the Lambda function to update.
        - `bucket-key`: The file name and path in s3 where the object should be uploaded to. See [s3 docs](https://docs.aws.amazon.com/cli/latest/reference/s3api/put-object.html).
    - secrets:
        - `AWS_ACCOUNT`: the account number for the aws environment the archive is to be uploaded to.
        - `AWS_REGION`: the account region for the aws environment the archive is to be upgraded to. It's easier to maintain if this is only set in one place.
        - `BUCKET_NAME`: The name of the bucket the archive is being uploaded to.

To read more about sharing workflows within the organization, see the [GitHub docs](https://docs.github.com/en/actions/using-workflows/sharing-workflows-secrets-and-runners-with-your-organization).

To read about using Starter Workflows, see [here](https://docs.github.com/en/actions/using-workflows/using-starter-workflows).

## The NodeJS `npm-publish.yaml` has the following steps

1. Publish
    - optional arguments:
        - `node-version`: The version of Node the package is to be published with. Defaults to the version in the project's `.nvmrc`, or `latest` if there isn't one. Pass `latest` to use the newest Node even when there is an `.nvmrc`.
        - `download-artifact`: Optional boolean value, to be used when building package separately prior to publishing.
        - `build-folder`: The folder to download the built package from.
        - `build-folder-path`: The path of the folder to download the built package to.
        - `args`: optional arguments for the npm publish command, such as --dry-run or --access=public.
    - secrets:
        - `NPM_AUTH_TOKEN`: the authorisation token to be used to publish the package to the NPMJS site.

## Examples

### Uploading to s3

If you want to include other branches, here's an example:

```YAML
if: startsWith( github.ref, 'refs/heads/feature/') || startsWith( github.ref, 'refs/heads/fix/') || ${{ github.ref_name == 'main' }}
```

### Uploading a single archive

On branch `feature/new-frontend`, the `dist.zip` is to be uploaded to the directory `backend` with the name `feature-new-frontend.zip` in the `nonprod` s3 bucket.

A folder structure that outputs the dist.zip built file:

```
project
|- src
|- test
|- dist
    |- dist.zip
```

The build and upload-to-s3 steps would look like the following:

```YAML
  build:
    uses: dvsa/.github/.github/workflows/nodejs-build.yaml@v7
    with:
      upload-artifact: true
      build-command: npm run build:prod

  upload-to-s3:
    uses: dvsa/.github/.github/workflows/upload-to-s3.yaml@v7
    with:
      environment: nonprod
      short-commit: ${{  needs.build-names.outputs.short_sha }}
      artifact: dist.zip
      bucket-key: backend/functionName/${{ needs.build-names.outputs.pretty_branch_name }}.zip
    permissions:
      id-token: write
    secrets:
      AWS_ACCOUNT: ${{ secrets.AWS_ACCOUNT }}
      AWS_REGION: ${{ secrets.AWS_REGION }}
      BUCKET_NAME: ${{ secrets.S3_BUCKET_NAME }}
```

The output `build-names.outputs.pretty_branch_name` is resolved from the branch name, giving the output `feature-new-frontend`. In the s3 bucket, the object has been uploaded to the specified location: `backend/functionName/feature-new-frontend.zip`.

### With nested directories

On branch `feature/new-frontend`, the `dist.zip` is located within `build/artifacts/` and the contents of `dist` should not all be saved.

A folder structure that outputs the dist.zip built file:

```
project
|- src
|- test
|- build
|   |- artifacts
|       |- dist.zip
```

The build and upload-to-s3 steps would have the following inputs:

```YAML
  build:
    uses: dvsa/.github/.github/workflows/nodejs-build.yaml@v7
    with:
      upload-artifact: true
      build-folder: build
      build-folder-path: build/artifacts
      build-command: npm run build:prod

  upload-to-s3:
    uses: dvsa/.github/.github/workflows/upload-to-s3.yaml@v7
    with:
      environment: dev
      short-commit: ${{ needs.build-names.outputs.short_sha }}
      artifact: dist.zip
      build-folder: build
      bucket-key: functionName/${{ needs.build-names.outputs.pretty_branch_name }}.zip
    permissions:
      id-token: write
    secrets:
      AWS_ACCOUNT: ${{ secrets.AWS_ACCOUNT }}
      AWS_REGION: ${{ secrets.AWS_REGION }}
      BUCKET_NAME: ${{ secrets.S3_BUCKET_NAME }}
```

In the s3 bucket, the file `build/artifacts/dist.zip` has been uploaded to the specified location: `backend/functionName/feature-new-frontend.zip`.

### Uploading a multiple archives using a matrix

On branch `feature/new-frontend`, multiple lambda archvies are generated from the build command and need to be uploaded to the directory `backend/<lambda-name>` with the name `feature-new-frontend.zip` in the `nonprod` s3 bucket.

A folder structure that outputs the following zip built files:

```
project
|- src
|- test
|- dist
    |- lambdaA.zip
    |- lambdaB.zip
```

The upload-to-s3 action with a matrix strategy defined:

```YAML
  upload-to-s3:
    uses: dvsa/.github/.github/workflows/upload-to-s3.yaml@v7
    strategy:
      matrix:
        buildName: [
            lambdaA,
            lambdaB
        ]
    with:
      environment: nonprod
      short-commit: ${{  needs.build-names.outputs.short_sha }}
      artifact: ${{ matrix.buildName }}.zip
      bucket-key: backend/${{ matrix.buildName }}/${{ needs.build-names.outputs.pretty_branch_name }}.zip
    permissions:
      id-token: write
    secrets:
      AWS_ACCOUNT: ${{ secrets.AWS_ACCOUNT }}
      AWS_REGION: ${{ secrets.AWS_REGION }}
      BUCKET_NAME: ${{ secrets.S3_BUCKET_NAME }}
```

In the s3 bucket, the objects have been uploaded to the specified location: `backend/lambdaA/feature-new-frontend.zip` and `backend/lambdaB/feature-new-frontend.zip`.

## The `update-ssm-parameter.yaml` workflow has the following steps:

This workflow overwrites a single AWS Systems Manager Parameter Store value, typically from a GitHub secret or variable.

1. Arguments
   - `environment`: The GitHub environment to run in.
   - `parameter-name`: Full name of the parameter.
   - `parameter-type`: `String`. Default is `String`.
   - secrets:
      - `AWS_REGION`: the account region for the aws environment the archive is to be upgraded to. It's easier to maintain if this is only set in one place.
      - `AWS_ROLE_TO_ASSUME_ARN`: The ARN for the role assume to run `ssm:PutParameter`.
      - `PARAMETER_VALUE`: The value to store.

2. Steps
   - Configure aws credentials
   - Update SSM parameter with `aws ssm put-parameter --overwrite`.

```YAML
  update-ssm-parameter:
    uses: dvsa/.github/.github/workflows/update-ssm-parameter.yaml@v7
    with:
      environment: nonprod
      parameter-name: /project/nonprod/client-secret
    permissions:
      id-token: write
    secrets:
      AWS_REGION: ${{ secrets.AWS_REGION }}
      AWS_ROLE_TO_ASSUME_ARN: ${{ secrets.AWS_ROLE_TO_ASSUME_ARN }}
      PARAMETER_VALUE: ${{ secrets.CLIENT_SECRET }}
```

## The Java `java-snyk-update.yaml` workflow has the following steps:

This workflow can be used to update a Java project within Snyk, typically invoked after a merge has been approved.

Due to a limitation with GitHub integration for Java projects, this workflow will ensure the results from snyk-cli and
IDE integration matches those on the Snyk website.

1. Security
   - arguments:
      - `java_version`: The version of Java required to compile the repository. Default is 11.
      - `snyk_project`: Unique project name that snyk monitor will use to publish results for.
   - secrets:
      - `SNYK_TOKEN`: The authorisation token required for snyk. 
      - `USER_NAME`: Relevant GitHub username required to access private packages.
      - `ACCESS_TOKEN`: Relevant GitHub access token required to access private packages.
      - `PACKAGE_REPO`: Repo to use to retrieve packages from.

2. Steps
   - Checkout Project
     - Checkout branch from GitHub.
   - Install Java 
     - Install the specified version of AWS Corretto, default is version 11.
   - Generate Maven Settings
     - Create a settings file inside the .m2 folder which is required to allow custom packages within the POM to be downloaded from GitHub Packages.
   - Generate settings file
     - Generate `settings.yaml` file within the project /config directory, to allow custom environment variables to be set.
   - Install and Authorise Snyk-CLI
     - Download and install the latest version of Snyk-CLI and authorise with the specific secret.
   - Maven Compile
     - Run `mvn clean compile` to download all dependencies require by the project.
   - Run Snyk Monitor
     - Run `snyk monitor` with the supplied `snyk_project` argument to push results to Snyk, typically after a PR has been approved.

## Example

```YAML
   on:
     pull_request:
       types:
         - closed
   
   jobs:
     security:
       if: github.event.pull_request.merged == true
       uses: dvsa/.github/.github/workflows/java-security.yaml@v7
       with:
         java_version: 11
         snyk_project: smc-w53
       secrets:
         SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
         USER_NAME: ${{ secrets.SMC_USER_NAME }}
         ACCESS_TOKEN: ${{ secrets.SMC_ACCESS_TOKEN }}
         PACKAGE_REPO: ${{ secrets.SMC_PACKAGE_REPO }}
```
## The Terraform `terraform-static.yaml` workflow

### Background

This workflow can be used to check against known configuration vulnerabilities, formatting and linting issues within the terraform code. It will also scan any containers (incl. dev containers) that exist within that repo.

This is configured to run on PR to help with reviews of the terraform code quality. It accepts an optional `terraform_version` input; the Checkov scan and changed file scan run in parrallel.

From a security scan perspective the Checkov scans will scan recursively any configuration files from the root of the repo. It may inadvertantly scan any other files that fall within the remit of the checkov scans as well.

The repo will detect any changed files in the PR and anything with a .tf extension it will run terraform fmt -check as well as tflint. Through a quirk of tflint it will actually scan the entire directory even if --filter is used and output any global errors (e.g. invalid input errors). Any global errors will override any file based filters, these will need to be corrected before any other advisories can be seen.

To preven this automatically running the on pull request configuration has been commented out. This will need uncommenting prior to use.

### Steps

  - Checkov Scan
      - Checkout Project
          - Checkout branch from GitHub.
          - Run Checkov scan from `.` highlighting critical vulnerabilities

    - Check modified files
        - Check PR for for modified files and then check for any files with tf extention
          - Run terraform fmt against modified files
          - Run tflint recursively and filters on findings for modified files

### Secrets

None

### Inputs

- `terraform_version` (optional): Terraform CLI version to install. Defaults to `1.17.2`.

```yaml
jobs:
  terraform-static:
    uses: dvsa/.github/.github/workflows/terraform-static.yaml@v7
    with:
      terraform_version: '1.17.2'
```

## The Terraform `terraform-static-full.yaml` workflow

### Background

This workflow follows a similar function as the terraform-static.yaml workflow but does not only run on the changes files in the repo but runs globally against all configuration files.

### Steps
  - Checkov Scan
      - Checkout Project
          - Checkout branch from GitHub.
  - Terraform fmt check
      - Checkout Project
          - Checkout branch from GitHub.
      - Run Terraform fmt action
          - Run terraform fmt recursively check from `.` highlighting formatting issues
  - tflint check
      - Checkout Project
          - Checkout branch from GitHub.
      - Run tflint action
          - Run tflint recursively check from `.` highlighting lint issues issues


### Secrets

None

### Inputs

When called form the project repositories the owners will need to specify a schedule. This will need to be specified in the 'on' trigger as part of the workflow (example provided below for every Monday at 0600).

- `terraform_version` (optional): Terraform CLI version to install. Defaults to `1.17.2`.

```YAML

name: terraform-static-full

on:
  schedule:
    if: github.repository != 'dvsa/.github'
    - cron: '* 6 * * mon'

```

## The Java `java-security.yaml` workflow has the following steps:

This workflow can be used to check that the project does not contain any security vulnerabilities identified by Snyk.
Typically, this would run on push so the action result can be used to validate a branch restriction prior to merging

1. Security
    - arguments:
        - `java_version`: The version of Java required to compile the repository. Default is 11.
        - `snyk_threshold`: Unique project name that snyk monitor will use to publish results for.
    - secrets:
        - `SNYK_TOKEN`: The authorisation token required for snyk.
        - `USER_NAME`: Relevant GitHub username required to access private packages.
        - `ACCESS_TOKEN`: Relevant GitHub access token required to access private packages.
        - `PACKAGE_REPO`: Repo to use to retrieve packages from.

2. Steps
    - Checkout Project
        - Checkout branch from GitHub.
    - Install Java
        - Install the specified version of AWS Corretto, default is version 11.
    - Generate Maven Settings
        - Create a settings file inside the .m2 folder which is required to allow custom packages within the POM to be downloaded from GitHub Packages.
    - Generate settings file
        - Generate `settings.yaml` file within the project /config directory, to allow custom environment variables to be set.
    - Install and Authorise Snyk-CLI
        - Download and install the latest version of Snyk-CLI and authorise with the specific secret.
    - Maven Compile
        - Run `mvn clean compile` to download all dependencies require by the project.
    - Run Snyk Monitor
        - Run `snyk test` with the supplied `snyk_threshold`.

## Example

```YAML
   on:
     pull_request:
       types:
         - closed
   
   jobs:
     security:
       if: github.event.pull_request.merged == true
       uses: dvsa/.github/.github/workflows/java-security.yaml@v7
       with:
         java_version: 11
         snyk_project: smc-w53
       secrets:
         SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
         USER_NAME: ${{ secrets.SMC_USER_NAME }}
         ACCESS_TOKEN: ${{ secrets.SMC_ACCESS_TOKEN }}
         PACKAGE_REPO: ${{ secrets.SMC_PACKAGE_REPO }}
```

## The Java `Java-test.yaml` workflow has the following steps:

This workflow can be used to run unit tests against a repository.  Typically, this would run on
push so the action result can be used to validate a branch restriction prior to merging.

1. Test
   - arguments:
      - `config_file_contents`: Any specific values required to populate the `settings.yaml` file. 
      - `java_version`: The version of Java required to run the unit tests. Default is 11.
   - secrets:
      - `USER_NAME`: Relevant GitHub username required to access private packages.
      - `ACCESS_TOKEN`: Relevant GitHub access token required to access private packages.
      - `PACKAGE_REPO`: Repo to use to retrieve packages from.

2. Steps
    - Checkout Project
        - Checkout branch from GitHub.
    - Install Java
        - Install the specified version of AWS Corretto, default is version 11.
    - Generate Maven Settings
        - Create a settings file inside the .m2 folder which is required to allow custom packages within the POM to be downloaded from GitHub Packages.
    - Generate settings file
        - Generate `settings.yaml` file within the project /config directory, to allow custom environment variables to be set.
    - Maven Test
        - Run `mvn clean test` to run unit tests within the repository.

## Example

```YAML
on:
  push:
    branches:
      - '**'

jobs:
  unit-test:
    uses: dvsa/.github/.github/workflows/java-test.yaml@v7
    with:
      config_file_contents: |
        environment: development
        secretkey: default-secret-name
      java_version: 11
    secrets:
      USER_NAME: ${{ secrets.SMC_USER_NAME }}
      ACCESS_TOKEN: ${{ secrets.SMC_ACCESS_TOKEN }}
      PACKAGE_REPO: ${{ secrets.SMC_PACKAGE_REPO }}
```
## PHP Actions

### php-security | php-library-security
These actions carry out scans of dependencies introduced by composer using SNYK tooling to help identify any vulnerabilities. 
This action should be run on push to main, pull requests and schedule.

```YAML
  name: Security analysis

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 1'
 
jobs:
  security:
    uses: dvsa/.github/.github/workflows/php-security.yml@v7
    secrets:
      SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```
if using library version amend 
```YAML
   uses: dvsa/.github/.github/workflows/php-security.yml@v7
```
to 

```YAML
 uses: dvsa/.github/.github/workflows/php-library-security.yml@v7

```

Secrets:
* [REQUIRED] `SNYK_TOKEN` - one can be inherited from the organisation - contact shaun.hare@dvsa.gov.uk or a DVSA member of your team to get that enabled.

Inputs:
* [REQUIRED] `php-version` - list of strings of all php versions which the workflow will run against
* [OPTIONAL - php-library-security only] `fail-fast` - boolean to control whether all steps in the matrix should be run, even if one of them fails

### php-static  | php-library-static

These actions are for static code analysis using PSALM and will rull on PR and schedule. For advice contact a DVSA member of your team.
This action should be run on push to main, pull requests and schedule.

```YAML
name: Static analysis

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  
 
jobs:
  static:
    uses: dvsa/.github/.github/workflows/php-static.yml@v7
```
if using library version amend 
```YAML
   uses: dvsa/.github/.github/workflows/php-static.yml@v7
```
to 

```YAML
 uses: dvsa/.github/.github/workflows/php-library-static.yml@v7

```

Secrets:
* [REQUIRED] `SNYK_TOKEN` - one can be inherited from the organisation - contact shaun.hare@dvsa.gov.uk or a DVSA member of your team to get that enabled.

Inputs:
* [REQUIRED] `php-version` - list of strings of all php versions which the workflow will run against
* [OPTIONAL - php-library-static only] `fail-fast` - boolean to control whether all steps in the matrix should be run, even if one of them fails
* [OPTIONAL]  `severity-threshold` - string to set threshold for which snyk report the vulnerabilities and fails the action, valid levels are `high` | `medium` | `low`
* [OPTIONAL - php-library-static only] `stability` - array of strings to test based on composer package stability. Defaults to `["prefer-lowest", "prefer-stable"]`

### php-tests | php-library-tests
 
This action should be run on push to main, pull requests and schedule.

```YAML
name: PHP Unit Tests 

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  
 
jobs:
  static:
    uses: dvsa/.github/.github/workflows/php-tests.yml@v7
    with: 
     php_versions: "[\"7.4\",\"8.0\"]"
```
if using library version amend 
```YAML
   uses: dvsa/.github/.github/workflows/php-tests.yml@v7
```
to 

```YAML
 uses: dvsa/.github/.github/workflows/php-library-tests.yml@v7

```

Secrets:
* [REQUIRED] `SNYK_TOKEN` - one can be inherited from the organisation - contact shaun.hare@dvsa.gov.uk or a DVSA member of your team to get that enabled.

Inputs:
* [REQUIRED] `php-version` - list of strings of all php versions which the workflow will run against
* [OPTIONAL] `fail-fast` - boolean to control whether all steps in the matrix should be run, even if one of them fails
* [OPTIONAL] `phpunit-config-file` - the phpunit configuration file to use with `vendor/bin/phpunit`, default is empty/not defined thus resorting to default behaviour when a configuration file (`-c` or `--configuration`) is not specified. 

## The `check-pr-title.yaml` starter workflow

This workflow will check the title of a pull request and ensure it follows the conventional commit specification.

The workflow uses the shared `conventional-commits.yaml` reusable workflow, which runs the internal `commitlint` action from this repository.
