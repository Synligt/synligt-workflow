# Synligt for GitHub Actions

Turn a merged pull request into a Bluesky draft. Synligt supplies generation
for the first three drafts per repository.

## Install

Copy [`synligt.yml`](synligt.yml) to `.github/workflows/synligt.yml` on your
repository's default branch. The file uses GitHub's built-in workflow identity
and repository permissions.

Open **Actions → Synligt → Run workflow** and enter the number of a meaningful
pull request already merged into the default branch. You can also merge a new
PR. Read and copy the draft from the workflow run summary.

After three successful drafts, the summary links to GitHub sign-up. The
repository owner or GitHub organization owner can sign up to continue the
pilot. Rerunning a workflow for a PR with a saved draft returns that draft.

## What Synligt reads

The workflow sends repository context and merged PR titles, descriptions, and
changed file paths to Synligt. Synligt screens this evidence and sends the
project context and screened PR text to Anthropic. The generated post appears
in the GitHub Actions run summary, which follows the repository's visibility.
GitHub Actions must be enabled for the repository and permitted to call the
public reusable workflow.

A good PR description explains what changed and why it matters to users.
Routine maintenance and PRs that lack shareable evidence are skipped.
