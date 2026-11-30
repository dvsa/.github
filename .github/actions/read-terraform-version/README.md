# Read Terraform version

Reads and validates an exact Terraform CLI version from the repository root `.terraform-version` file.

The file must contain one version in `major.minor.patch` format, such as `1.17.2`. The action fails if the file is missing or does not contain an exact version.

## Outputs

- `version`: The validated Terraform CLI version.

## Usage

```yaml
- uses: actions/checkout@v7
- id: terraform-version
  uses: dvsa/.github/.github/actions/read-terraform-version@v7
- uses: hashicorp/setup-terraform@v4
  with:
    terraform_version: ${{ steps.terraform-version.outputs.version }}
```
