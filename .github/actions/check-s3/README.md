# check-s3

Check whether an object (or any object of a given type) exists in an S3 bucket. Emits two outputs: `s3_existence` for a basic `aws s3 ls s3://bucket/path` listing, and `file_existence` for the most recent object whose key **contains** `path` **and ends with** `file_type`. The latest matching object's URL is appended to `GITHUB_STEP_SUMMARY`.

Migrated from `dvsa/appdev-github-actions` (the `check_s3` composite) in Nov 2026; renamed to kebab-case to match sibling composites in this repo.

Requires AWS credentials to be configured on the runner first — use `dvsa/.github/.github/actions/aws-auth@v7` beforehand.

> **Filter semantics.** `s3_existence` is a prefix check (that's how `aws s3 ls` matches). `file_existence` uses JMESPath `contains(Key, …)`, which matches `path` anywhere in the key — not only as a prefix. If two environments share a key segment (e.g. `releases/` and `historic/releases/`) you'll get hits from both. Pass a sufficiently unique `path` or add your own uniqueness suffix.

## Inputs

| Input       | Required | Description                                                               |
| ----------- | -------- | ------------------------------------------------------------------------- |
| `bucket`    | yes      | S3 bucket name.                                                           |
| `path`      | yes      | Substring that must appear in the object key (not strictly a prefix).     |
| `file_type` | yes      | Suffix the object key must end with (e.g. `.zip`).                        |

## Outputs

| Output            | Description                                                      |
| ----------------- | ---------------------------------------------------------------- |
| `s3_existence`    | `YES` if the prefix returns any listing, `NO` otherwise.         |
| `file_existence`  | `YES` if the latest matching file was found, `NO` otherwise.     |

## Example

```yaml
- uses: dvsa/.github/.github/actions/aws-auth@v7
  with:
    aws_role:       github-actions-read
    aws_account_id: ${{ vars.AWS_ACCOUNT_ID }}
    aws_region:     eu-west-1

- id: check
  uses: dvsa/.github/.github/actions/check-s3@v7
  with:
    bucket:    my-bucket
    path:      releases/v1.2.3/
    file_type: .zip

- if: steps.check.outputs.file_existence == 'YES'
  run: echo "Found the release artifact."
```
