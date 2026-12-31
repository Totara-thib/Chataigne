# Workflow actions

`actions.lock` records the commit of every action `build.yml` uses, including
the actions called by `.github/actions/upload`. After adding an action or
changing a `uses:` line in either place, regenerate it with the
[actions-lock extension](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies)
of the GitHub CLI and commit it with the change:

```bash
gh extension install github/gh-actions-lock   # once
gh actions-lock
```

An action missing from the lockfile makes the job that uses it fail.
