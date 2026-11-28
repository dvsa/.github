# Deprecated

This composite action is deprecated and will be removed after the RFC-001 §7 grace period. It remains functional in the interim and now emits a `::warning::` on every run.

## Why

The action's public contract is "run any AWS CLI command passed as a string". That shape is an arbitrary-command runner dressed up as a helper: historically it also interpolated the input directly into the `run:` body at YAML-expansion time, which allowed callers who passed untrusted strings through `command` to break out of the intended AWS invocation and execute arbitrary shell in a job that had already assumed AWS credentials. The YAML-paste injection has been closed (inputs now travel via `env:`), but the underlying "run whatever the caller passes" shape remains unsafe by design. The right answer is to not have the composite at all.

## Known regression during the grace period

Closing the YAML-paste hole means the action now word-splits `command` through POSIX shell rules only. **Quoted arguments no longer work:** passing `command: '--bucket "my bucket" --key foo'` sends `--bucket`, `"my`, `bucket"`, `--key`, `foo` to the CLI. In the legacy implementation YAML + shell double-interpretation happened to parse the quotes correctly. Callers that rely on quoted arguments should migrate to the recommended replacement **now** rather than wait for the 180-day removal; the replacement (writing your own `run:` step) preserves the usual shell quoting rules.

## Replacement

Assume credentials with [`aws-auth`](../aws-auth) and then write your own explicit `run:` step. Arguments stay as literal shell tokens — no composite wrapping, no indirection, no interpolation surface.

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

For the narrow cases where the composite was genuinely useful (parameterising a single command across many jobs), either call a purpose-specific reusable workflow in `dvsa/.github/.github/workflows/` (e.g. `update-lambda-function.yaml`) or write a thin service-specific composite that takes structured inputs, not a shell string.

## Timeline

| When                              | What                                                                     |
| --------------------------------- | ------------------------------------------------------------------------ |
| This change merges                | Every run of `aws-cli` emits a deprecation `::warning::`.                |
| T+180 days (per RFC-001 §7)       | Follow-up PR removes the action.                                         |

If you maintain a caller still pinned to this action, open an issue on `dvsa/.github` with the label `migration` so we can help you move.

## Related

- `dvsa/appdev-github-actions/.github/actions/assume-and-run-aws` — bundled role-assumption + CLI runner, also deprecated (`DEPRECATED.md` in that repo). Previously named as the replacement pair alongside this action; the actual replacement for both is `aws-auth` + your own `run:`.
