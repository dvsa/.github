# Read Terraform version

Reads and validates an exact Terraform CLI version from a `.terraform-version` file. By default, the action looks in the repository root.

The file must contain one version in `major.minor.patch` format, such as `1.17.2`. The action fails if the file is missing or does not contain an exact version. Use the `version_file` input for a file in a subdirectory; paths are relative to the repository root and must resolve inside the repository.

## Outputs

- `version`: The validated Terraform CLI version.
- `version_file` (optional): Relative path to the version file. Defaults to `.terraform-version`.

## Usage

```yaml
- uses: actions/checkout@v7
- id: terraform-version
  uses: dvsa/.github/.github/actions/read-terraform-version@v7
- uses: hashicorp/setup-terraform@v4
  with:
    terraform_version: ${{ steps.terraform-version.outputs.version }}
```

For a version file under `components/`, override the path:

```yaml
- uses: actions/checkout@v7
- id: terraform-version
  uses: dvsa/.github/.github/actions/read-terraform-version@v7
  with:
    version_file: components/.terraform-version
- uses: hashicorp/setup-terraform@v4
  with:
    terraform_version: ${{ steps.terraform-version.outputs.version }}
```
