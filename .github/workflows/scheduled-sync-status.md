name: Record scheduled sync status

on:
  workflow_run:
    workflows: ["Sync Garmin CN to Garmin Global"]
    branches: [master]
    types: [completed]

permissions:
  contents: write

concurrency:
  group: record-scheduled-sync-status

jobs:
  record:
    if: github.event.workflow_run.event == 'schedule' && github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    timeout-minutes: 5

    steps:
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
        with:
          ref: ${{ github.event.repository.default_branch }}

      - name: Record a successful run for the UTC week
        env:
          RUN_URL: ${{ github.event.workflow_run.html_url }}
          RUN_UPDATED_AT: ${{ github.event.workflow_run.updated_at }}
          DEFAULT_BRANCH: ${{ github.event.repository.default_branch }}
        run: |
          set -euo pipefail

          status=.github/scheduled-sync-status.md
          week=$(date -u +%G-W%V)

          if [ -f "$status" ] && grep -Fxq -- "- UTC week: $week" "$status"; then
            exit 0
          fi

          printf '# Scheduled sync status\n\n- UTC week: %s\n- Result: success\n- Run updated at: %s\n- GitHub Actions run: %s\n' \
            "$week" "$RUN_UPDATED_AT" "$RUN_URL" > "$status"

          git config user.name 'github-actions[bot]'
          git config user.email '41898282+github-actions[bot]@users.noreply.github.com'
          git add -- "$status"
          git commit -m 'Record successful scheduled sync'
          git push origin "HEAD:refs/heads/$DEFAULT_BRANCH"
