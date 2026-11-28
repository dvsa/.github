# aws-cli (deprecated)

**This action is deprecated — see [DEPRECATED.md](DEPRECATED.md).** Prefer writing a plain `run: aws …` step after the [`aws-auth`](../aws-auth) composite. The action remains available during the RFC-001 §7 grace period and emits a `::warning::` on every run.

## What it does (for existing callers)

Runs `aws` with the supplied argument string on a runner that already has AWS credentials established (typically by a prior `aws-auth` step).

#### Prerequisites

Caller has already configured AWS credentials — this action does **not** assume a role.

#### Inputs

| Input     | Required | Description                                                                 |
| --------- | -------- | --------------------------------------------------------------------------- |
| `command` | yes      | Argument string passed to the `aws` CLI. MUST come from a trusted source.   |

#### Outputs

None.

#### Legacy usage

```yaml
- uses: dvsa/.github/.github/actions/aws-auth@v7
  with:
    aws_role:       ${{ vars.AWS_DEPLOY_ROLE }}
    aws_account_id: ${{ vars.AWS_ACCOUNT_ID }}
    aws_region:     ${{ vars.AWS_REGION }}

- uses: dvsa/.github/.github/actions/aws-cli@v7
  with:
    command: "s3 ls"
```

#### Recommended replacement

```yaml
- uses: dvsa/.github/.github/actions/aws-auth@v7
  with:
    aws_role:       ${{ vars.AWS_DEPLOY_ROLE }}
    aws_account_id: ${{ vars.AWS_ACCOUNT_ID }}
    aws_region:     ${{ vars.AWS_REGION }}

- name: List S3 buckets
  shell: bash
  run: aws s3 ls
```
