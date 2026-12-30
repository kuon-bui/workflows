# workflows

Reusable GitHub Actions workflows shared across repositories.

## `ansible-deploy.yml`

Joins the tailnet, then runs the calling repository's own playbook against its VPS.

The calling repository needs:

- `deploy/ansible/deploy.yml`, with its `ansible.cfg`, inventory and vault next to it. The playbook receives `app_version`.
- The six secrets listed below, set as repository secrets.

The job runs in the caller's `production` environment, one deploy at a time per repository.

Add `.github/workflows/deploy.yml` to the calling repository:

```yaml
name: Deploy

on:
  workflow_call:
    inputs:
      version:
        description: Image version to deploy (X.Y.Z)
        required: true
        type: string
  workflow_dispatch:
    inputs:
      version:
        description: Image version to deploy (X.Y.Z) — also used for rollbacks
        required: true
        type: string

jobs:
  deploy:
    permissions:
      contents: read
    uses: kuon-bui/workflows/.github/workflows/ansible-deploy.yml@v1
    with:
      version: ${{ inputs.version }}
    secrets:
      TS_OAUTH_CLIENT_ID: ${{ secrets.TS_OAUTH_CLIENT_ID }}
      TS_OAUTH_SECRET: ${{ secrets.TS_OAUTH_SECRET }}
      VPS_SSH_PRIVATE_KEY: ${{ secrets.VPS_SSH_PRIVATE_KEY }}
      VPS_SSH_KNOWN_HOSTS: ${{ secrets.VPS_SSH_KNOWN_HOSTS }}
      DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
      ANSIBLE_VAULT_PASSWORD: ${{ secrets.ANSIBLE_VAULT_PASSWORD }}
```

To deploy from a release workflow, call that file and pass the secrets on:

```yaml
  deploy:
    uses: ./.github/workflows/deploy.yml
    with:
      version: ${{ needs.release-please.outputs.version }}
    secrets: inherit
```

## Versioning

Callers pin a major tag. Move `v1` for compatible changes; create `v2` when inputs, secrets or the expected layout change.
