# Deployment

The site ships as a container image on GHCR and is deployed to the `vortex` host
by Ansible on that host.

## How a release works

1. A push to `main` (or a `v*` tag, or a manual run) starts the
   `Publish Docker image` workflow in `.github/workflows/publish-image.yml`.
2. The `build` and `build-arm64` jobs push per-architecture images by digest and
   the `merge` job publishes the multi-arch manifest. The image name is
   `ghcr.io/<owner>/<repo>`, for this repository usually
   `ghcr.io/tekkifox/vortexservers_co_uk:latest`.
3. On `main` only, the `deploy` job runs on the self-hosted runner labelled
   `vortexservers` on the `vortex` host. The `merge` job exposes the new
   multi-arch manifest digest as its `digest` output, and the `deploy` job
   reads the repository secret `VORTEX_IAC_TOKEN` (a GitLab token for GitLab
   project `90586059`, `tekkifox/vortexservers_iac`). Using the GitLab API it:
   - fetches the stack's `compose.yaml` and the pin test
     `test_converge_and_pins.py` from `main`;
   - if both already pin the new digest, reports the pin as current and stops
     successfully;
   - otherwise replaces the image digest in `compose.yaml` (keeping the
     readable tag) and the matching map value in `test_converge_and_pins.py`,
     then commits both files to `main` in one commit, for example
     `ci: pin vortexservers_co_uk to sha256:<short digest>`;
   - triggers a vortex stacks converge pipeline
     (`pipeline_kind=converge`, `converge_host=vortex`, `converge_mode=stacks`,
     `converge_ref=main`), plays the `converge_vortex` job, and waits up to
     about 25 minutes for it to succeed. The job fails if the converge job
     fails or is canceled.

   The stack is driven by Ansible from `tekkifox/vortexservers_iac`, so the
   digest is changed there rather than by pulling directly on the host. No
   `fleet-deploy` call is made by this workflow.

The stack is owned by Ansible, not Portainer. It runs from
`/home/ross/stacks/vortex-vortexservers-co-uk` on the `vortex` host
(`vortex-vortexservers-co-uk` / `vortexservers.co.uk`) and was cut over to
Ansible on 2026-11-14. The Ansible tree that owns it is `tekkifox/vortexservers_iac`
(GitLab project `90586059`), which is also where configuration changes and the
digest pin belong, not here. The collection's local
`fleet-deploy [--gitlab-source <sha>] <host> <stack>[,<stack>...] [deploy|restart]`
wrapper still exists on the host, but the workflow now uses a GitLab commit to
the pin followed by a stacks converge.

## Required GitHub secrets

- `VORTEX_IAC_TOKEN` - GitLab token for project `90586059`
  (`tekkifox/vortexservers_iac`) with permission to read and commit to `main`
  and trigger pipelines. The `deploy` job uses it to pin the image digest and
  start the vortex stacks converge pipeline.

The image build and publish jobs use only the built-in `GITHUB_TOKEN`. No other
repository secrets are required by the workflow.

## Manual deploy

Dispatch the `Publish Docker image` workflow from the Actions tab with `main`
selected: the image is rebuilt, the `merge` job exports its manifest digest,
and the `deploy` job pins that digest in `vortexservers_iac` and runs the
converge. A tag push or a dispatch on any other branch publishes an image but
skips the deploy, because the job is gated on `github.ref == 'refs/heads/main'`.

From the `vortex` host, the collection's wrapper can still be run directly, but
it deploys whatever digest is currently pinned in `vortexservers_iac`:

```bash
sudo /usr/local/bin/fleet-deploy vortex vortex-vortexservers-co-uk deploy
```

## Stack configuration

The stack runs the published image on port `3000`, joined to the external
`proxy` Docker network, with `restart: always`. Its environment lives in the
Ansible-managed `stack.env` next to the compose file on the host:

- `IMAGE_NAME` - `ghcr.io/tekkifox/vortexservers_co_uk:latest`
- `SITE_NAME` - your public site name
- `SITE_URL` - optional canonical public origin (`https://www.vortexservers.co.uk` by default) used by `sitemap.xml` and `robots.txt`
- `PELICAN_API_BASE_URL` - Pelican client API root, usually `https://panel.example.com/api/client`
- `PELICAN_CLIENT_API_TOKEN` - Pelican client/account API token, using the full `secret_token` value from Pelican
- `NEXT_PUBLIC_PELICAN_PANEL_URL` - public panel URL used in links
- `GITHUB_REPO` - `owner/repo` path for the Decap backend
- `GITHUB_OAUTH_CLIENT_ID` - GitHub OAuth app client ID
- `GITHUB_OAUTH_CLIENT_SECRET` - GitHub OAuth app client secret
- `GITHUB_CONTENT_TOKEN` - optional GitHub token used to read private CMS content at runtime

Create the GitHub OAuth app with a callback URL of
`https://your-site.example.com/callback`.

## Compose file in this repository

`docker-compose.stack.yml` mirrors the stack definition for reference. The
authoritative copy is the Ansible-managed one on the host; editing the file here
does not change the running stack. `docker-compose.yml` remains the local
development compose file with a build context.

## Registry access

If the GHCR package is private, the host must be able to pull it: log in to
`ghcr.io` on the deploy host with a token that has `read:packages`, or make the
package public. The deploy job itself never pulls the image; the vortex stacks
converge on the host pulls the pinned digest.
