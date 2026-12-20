# Synligt for GitHub Actions

Turn a merged pull request into a Bluesky draft.

## Quickstart

1. **Install.** Enable GitHub Actions and allow public reusable workflows. Copy
   [`synligt.yml`](synligt.yml) to `.github/workflows/synligt.yml` on your default
   branch. No API key is needed.
2. **Run Synligt.** In your repository, go to **Actions → Synligt → Run workflow**
   and enter the number of a pull request already merged into the default branch.
   Choose one that explains what changed and why it matters to users. New merges
   into the default branch can also create drafts automatically.
3. **Review and publish.** Open the completed run’s **Summary** and select
   **Review and publish in Synligt**. On a free draft, choose **Sign up to review
   and publish in Synligt** and sign in as the repository owner. The editor opens
   with that PR’s draft already filled in. Connect Bluesky if prompted, make any
   edits, and select **Approve and publish**. **Open in Bluesky** also opens the
   draft in Bluesky’s composer. If no draft was created, the summary explains why.

Each repository gets three free drafts. To get more, the repository owner or an
owner of its GitHub organization can use the sign-up link in the run summary.

## Automatic publishing

In the Synligt workspace, connect your Bluesky account and enable **Automatic
publishing** for the repository. Eligible default-branch merges after opt-in
publish to that account. The run summary links to the confirmed post or
explains why the draft stayed in GitHub Actions. For an unconfirmed attempt,
check Bluesky and rerun the original merge workflow.

## What Synligt reads

Synligt reads repository context, merged PR titles and descriptions, and changed
file paths. It sends project context and screened PR titles and descriptions to
Anthropic. Drafts from public repositories appear in public run summaries. Keep
sensitive details out of PR titles and descriptions.
