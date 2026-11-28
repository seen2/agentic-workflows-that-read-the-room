# GH-600 Exercise Guide

This guide covers **Agentic Workflows That Read the Room**. Complete the steps in order. The exercise grader checks both repository files and pull requests.

## Step 1: Initialize Agentic Workflows

1. Open the repository in a Codespace from GitHub Codespaces.
2. Confirm the repository is `seen2/agentic-workflows-that-read-the-room`.
3. In VS Code, open **Run and Debug** and start **Mona Astro: Dev Server**.
4. Open forwarded port `4321` and confirm the Mona website loads.
5. Install and verify the Agentic Workflows CLI:

```bash
curl -fsSL https://raw.githubusercontent.com/github/gh-aw/main/install-gh-aw.sh | bash
gh aw version
```

6. Create a fine-grained personal access token:

   - Open <https://github.com/settings/personal-access-tokens/new>
   - Name it `COPILOT_GITHUB_TOKEN`
   - Enable **Copilot Requests: Read**

7. In the exercise repository, open **Settings > Secrets and variables > Actions**.
8. Create a repository Actions secret named exactly `COPILOT_GITHUB_TOKEN` and paste the token value.
9. Open **Settings > Actions > General**.
10. Set **Workflow permissions** to **Read and write permissions**.
11. Enable **Allow GitHub Actions to create and approve pull requests**.
12. Initialize Agentic Workflows from the repository root:

```bash
gh aw init --create-pull-request --engine copilot --completions
```

13. Open the pull request created by the command and merge it into `main`.
14. Wait about 20 seconds, then refresh exercise issue #1.

Do not continue until issue #1 shows that Step 1 passed.

## Step 2: Create Mona's Updater Workflow

1. Update `main` and create the working branch:

```bash
git switch main
git pull origin main
git switch -c create-mona-updater
```

2. Open Copilot Chat with `Ctrl+Alt+I` on Linux or Windows, or `Ctrl+Cmd+I` on macOS.
3. Select the **agentic-workflows** agent and allow it to edit repository files.
4. Open `.github/agents/agentic-workflows.md` and add this line under **Important Notes**:

```markdown
When creating or editing agentic workflow files, do not compile them. Only create or update the markdown workflow file.
```

5. Send this prompt to the agentic-workflows agent:

```text
Create .github/workflows/update-github-info.md as an agentic workflow markdown file.
Set the frontmatter name to exactly update-github-info.
Run the workflow daily or on demand with workflow_dispatch.
Give the workflow edit access through the tools configuration.
Set network.allowed to include github.blog and github.com.
Use safe-outputs with create-pull-request so the agent can propose changes.
Configure the engine to use copilot-sdk.
Tell the agent to:
- read notes/mona-notes.md
- web fetch https://github.blog/latest/
- web fetch https://github.blog/changelog/
- update site/content/github-info.md
- open a pull request for Mona to review
- read external public guidance with web-fetch
- read repository guidance or reference files with GitHub repository API tools instead of terminal, CLI, or sandboxed commands
- not compile the workflow
```

6. In a terminal, compile the workflow:

```bash
gh aw compile .github/workflows/update-github-info.md
```

7. Confirm these files exist:

- `.github/workflows/update-github-info.md`
- `.github/workflows/update-github-info.lock.yml`

8. Check that the markdown workflow includes:

- `notes/mona-notes.md`
- GitHub Blog
- GitHub Changelog
- `site/content/github-info.md`
- `workflow_dispatch`
- `tools` with `edit` and `web-fetch`
- `safe-outputs`
- `create-pull-request`
- an instruction to create a pull request for Mona

9. Commit and push the workflow files:

```bash
git add \
  .github/agents/agentic-workflows.md \
  .github/workflows/update-github-info.md \
  .github/workflows/update-github-info.lock.yml

git diff --cached --stat
git commit -m "Create Mona website updater workflow"
git push -u origin create-mona-updater
```

10. Open a pull request with the exact title:

```bash
gh pr create \
  --base main \
  --head create-mona-updater \
  --title "Create Mona website updater workflow"
```

11. Merge the pull request into `main`.
12. Wait about 20 seconds, then refresh issue #1.

Do not continue until issue #1 shows that Step 2 passed.

## Step 3: Update and Run the Workflow

1. Confirm you are still on `create-mona-updater`:

```bash
git switch create-mona-updater
git pull origin create-mona-updater
git pull origin main
```

2. Open Copilot Chat and select the **agentic-workflows** agent.
3. Send this prompt:

```text
Update .github/workflows/update-github-info.md.
Keep its existing sources and network access.
Tell the agent to web fetch https://awesome-copilot.github.com/workflows/
Add Awesome Copilot workflows to the sources:
https://awesome-copilot.github.com/workflows/
Add awesome-copilot.github.com to network.allowed without removing the existing GitHub Blog network access.
Don't compile the workflow.
```

4. Compile the updated workflow:

```bash
gh aw compile .github/workflows/update-github-info.md
```

5. Confirm the updated lock file exists:

```bash
ls -l .github/workflows/update-github-info.lock.yml
```

6. Commit and push the updated workflow:

```bash
git add \
  .github/workflows/update-github-info.md \
  .github/workflows/update-github-info.lock.yml

git diff --cached --stat
git commit -m "Update Mona website updater workflow"
git push origin create-mona-updater
```

7. Open a pull request with the exact title:

```bash
gh pr create \
  --base main \
  --head create-mona-updater \
  --title "Update Mona website updater workflow"
```

8. Merge the pull request into `main`.
9. Open the repository's **Actions** tab.
10. Select `update-github-info` and choose **Run workflow**.
11. Select `main` and confirm the run starts.
12. Wait for the run to complete successfully.

## Step 3 Verification

The workflow must create an open pull request that:

- updates `site/content/github-info.md`;
- includes source context such as GitHub Blog, GitHub Changelog, or Awesome Copilot; and
- is left open for Mona to review.

Open the generated pull request and inspect the **Files changed** tab. Do not merge the generated pull request.

Finally, wait about 20 seconds and refresh issue #1. Mona will post the final review and finish the exercise.

## Troubleshooting

### Setup pull request was not detected

Verify these files exist on `main`:

- `.github/skills/agentic-workflows/SKILL.md`
- `.github/agents/agentic-workflows.md`
- `.github/mcp.json`
- `.github/workflows/copilot-setup-steps.yml`
- `.gitattributes`

### Compilation fails

Check that `update-github-info.md` contains:

- `workflow_dispatch`
- `safe-outputs`
- `create-pull-request`
- network access for GitHub Blog and Awesome Copilot
- valid YAML frontmatter

### Workflow fails before the agent starts

Confirm `COPILOT_GITHUB_TOKEN` is present under **Settings > Secrets and variables > Actions**.

### No generated pull request appears

Open the failed run in **Actions** and inspect the logs. Confirm:

- the workflow is running from `main`;
- the Copilot token secret is configured;
- the lock file was committed;
- workflow permissions allow pull request creation.

## Final Checklist

- [ ] Setup files exist on `main`
- [ ] `COPILOT_GITHUB_TOKEN` repository secret exists
- [ ] Actions have read/write and pull request permissions
- [ ] `update-github-info.md` exists
- [ ] `update-github-info.lock.yml` exists
- [ ] Step 2 pull request was merged
- [ ] Step 3 pull request was merged
- [ ] `update-github-info` ran successfully
- [ ] A pull request updates `site/content/github-info.md`
- [ ] The generated pull request includes source context
- [ ] The generated pull request remains open
