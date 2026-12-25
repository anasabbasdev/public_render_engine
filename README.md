# Release checks

The repository owner can request the private verification suite from **Actions → Request release checks → Run workflow** on `main`. This public job only requests a run. Check the result in the destination repository before releasing.

The workflow accepts no file, repository, branch or shell input. It never checks out application code or handles application credentials. Do not put personal information, recordings, signed links or diagnostic logs in this repository.

## Maintainer setup

1. Enable the destination check workflow on its default branch first. It must support manual dispatch on `main`.
2. Create the `private-check` environment here. Restrict its deployment branches to `main` only and protect changes to this workflow. Use environment secrets, not repository-wide secrets.
3. Set `CHECK_TARGET` to the destination repository name under the same owner. Set `CHECK_TOKEN` to a dedicated expiring credential limited to Actions write on that single repository. Grant no Contents access. This permission covers more than one workflow. Limit who can edit protected branches and revoke the credential when retiring the button.
4. Trigger one check and confirm that the matching run finished in the private repository. A successful public request alone does not establish that the check passed. Never repeat an unconfirmed request without checking the destination first.

Merge the cutover only after the replacement service has passed its deployment checks and the previous queue has drained. Retire unused repository credentials separately.
