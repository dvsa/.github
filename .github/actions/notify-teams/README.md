# notify-teams

Send an Adaptive Card notification to a Microsoft Teams Incoming Webhook.

Migrated from `dvsa/appdev-github-actions` (`notify-teams` composite) in Nov 2026 to consolidate DVSA central actions.

## Example

```yaml
- uses: dvsa/.github/.github/actions/notify-teams@v7
  with:
    webhook_url: ${{ secrets.TEAMS_WEBHOOK_URL }}
    title: 'Deploy to prod'
    status: 'success'
```
