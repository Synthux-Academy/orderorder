# orderorder

Housekeeping for the Synthux Academy GitHub organization. A scheduled workflow adds every open issue and pull request from all org repos to one tracker project.

Earlier restructuring plans are in [archive/](archive/).

## How it works

[.github/workflows/sync-tracker.yml](.github/workflows/sync-tracker.yml) runs every 6 hours, and on demand from the Actions tab.

1. Lists the URLs already in the tracker project.
2. Searches the org for open issues and pull requests, skipping archived repos.
3. Adds the ones that are missing.

The workflow only adds items. The project's built-in workflows update their status:

| Built-in workflow | Sets status to |
|---|---|
| Item added to project | Todo |
| Item closed | Done |
| Pull request merged | Done |
| Item reopened | Todo |

Item closed and Pull request merged are on by default. Turn on the other two in the project's Workflows menu.

Items are never removed. Archive old Done items in the project when the board gets long.

## Setup

### 1. Create the project

Org page → **Projects** → **New project** → Board or Table.

- Visibility: **Private** (Project settings → Danger zone). Only org members can see it.
- Note the project number in its URL: `github.com/orgs/Synthux-Academy/projects/<number>`.
- Turn on the built-in workflows listed above (project menu → Workflows).

### 2. Create a token

The default `GITHUB_TOKEN` cannot write to org projects, so the workflow needs a personal access token.

**Fine-grained token** (Settings → Developer settings → Fine-grained tokens):

| Setting | Value |
|---|---|
| Resource owner | Synthux-Academy |
| Repository access | All repositories |
| Repository permissions | Issues: Read, Pull requests: Read, Metadata: Read |
| Organization permissions | Projects: Read and write |

Org owners may have to approve the token under Org settings → Personal access tokens.

**Classic token** also works, with scopes `project` and `repo`. Use `public_repo` instead of `repo` if all tracked repos are public.

### 3. Add the secret and variable

Repo settings → Secrets and variables → Actions:

| Type | Name | Value |
|---|---|---|
| Secret | `TRACKER_TOKEN` | the token from step 2 |
| Variable | `TRACKER_PROJECT` | the project number from step 1 |

### 4. Run it

Actions → **Sync tracker** → **Run workflow**. The first run adds the whole current backlog. The log shows how many items were added.

## Limits

- Search returns at most 1000 open issues and 1000 open pull requests per run.
- Private repos are included only if the token can read them.
- A token expires on the date set when creating it. The workflow fails with an auth error after that: create a new token and replace `TRACKER_TOKEN`.
- In a private repo, each run uses about 1 minute of the org's Actions quota (around 120 minutes a month). Public repos run for free.
