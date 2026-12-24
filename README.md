# Instagram publisher

Publishes a queue of Instagram reels on a schedule, from GitHub's runners.

Instagram has no scheduling API: `/{ig-user}/media_publish` takes a
`creation_id` and nothing else, and an unpublished container expires after 24
hours. So a reel is posted by whatever process happens to be awake when it
falls due. This workflow is that process, which is why posting does not depend
on a laptop being switched on.

## Why this repository is public

Actions minutes, and nothing else. A post costs about 1.07 billable minutes,
so a busy queue needs tens of thousands of minutes a month. A private
repository on GitHub Free gets a $12/month compute allowance and is then
blocked; public repositories get unlimited minutes.

**Nothing secret belongs in this repository.** The queue — which names
accounts, captions and posting times — is deliberately not here. It lives on a
private repository and is fetched at run time.

## Configuration

Two repository secrets:

| Secret | What it is |
| --- | --- |
| `META_PUBLISH_TOKEN` | Meta system-user token with `instagram_content_publish`, `instagram_basic`, `pages_manage_posts`, `pages_read_engagement`, `pages_show_list` |
| `STATE_REPO_TOKEN` | Fine-grained PAT with **Contents: read and write** on the private queue repository, and no other permission |

`STATE_REPO` and `STATE_BRANCH` are set in the workflow's `env:` block.

## Running it

The workflow runs on `workflow_dispatch`, and a `schedule` cron that has
historically been unreliable on GitHub Free. Use the dispatch input `dry_run`
to see what would post without contacting Meta for anything.

## Licence

None. This is operational code published for the Actions allowance, not a
project seeking contributions. Issues and pull requests are not monitored.
