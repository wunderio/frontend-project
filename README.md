# Silta frontend project template

This is a basic repository template for deploying a node.js application with the Silta `frontend` chart.

The express application in index.js is just there as an example, feel free to replace it. The only requirements are:

- Your project's `package.json` should be in the repository root. 
- Your `package.json` includes a `build` command used to build the codebase after the installation of npm packages.
- Your `package.json` includes a `start` command used to start your application in the deployed environment.

## NVM (Node Version Manager)

It is recommended to use [NVM](https://github.com/nvm-sh/nvm) in order to switch on correct Node.js and npm versions with ease.

On Linux and MacOS use:
```shell
nvm use
```

On Windows use:
```shell
nvm use $($Get-Content .nvmrc)
```

## ArgoCD deployment

Projects created from this template deploy with [ArgoCD](https://argo-cd.readthedocs.io/) from
`k8s/`; there is no CircleCI deployment. The ArgoCD platform reads `k8s/<overlay>/apps.yaml`,
deploys the [Silta `frontend` chart](https://github.com/wunderio/charts/tree/master/frontend) with the
values in `k8s/<overlay>/values/`, and adds the cluster's defaults (domain, TLS, storage).

- `k8s/staging/`: the `main`/`master` branch deploys to the `staging` environment.
- `k8s/feature/`: a pull request from `feature/*`, `hotfix/*` or `epic/*` gets a `pr-<N>`
  environment only while it carries the `preview` label (create the label in the repository if
  it does not exist yet). Removing the label or closing the pull request deletes the environment.
- `.github/workflows/build.yml` builds the images on each push to a branch with an overlay
  here with [wunderio/argocd-actions](https://github.com/wunderio/argocd-actions), pushes them
  to `<registry>/<project>/` and commits the new tags to
  `k8s/<overlay>/values/frontend.yaml`. ArgoCD deploys that commit. Other branches and pull
  requests are validated only.

Add `k8s/develop/` or `k8s/production/` (copies of `k8s/staging/`) to deploy the `develop` or
`production` branch too. CI updates the tags of `main`/`master`, `develop`, `production` and pull
request branches, so a release is a merge to `production`: CI builds the `production` images,
commits their tags to `k8s/production/values/` and ArgoCD deploys that commit. Until
`k8s/production/` exists, `production` builds no images. To set production tags by hand instead,
set `COMMIT_PRODUCTION_TAGS` to `"false"` in `build.yml`. Every project needs
`k8s/staging/apps.yaml` on `main`/`master`: the staging environment creates the project's ArgoCD
project.

**This template repository never deploys itself.** The ArgoCD platform deploys only the
repositories it is set up to discover, and the build workflow skips the image and tag jobs when
the repository is a template.

### Setting up a new project

1. Create the repository from this template and make it discoverable as your ArgoCD platform
   requires (for example its name and a repository topic; GitHub copies no topics from a
   template).
2. Replace the placeholders. Your platform team has the values:
   - `PROJECT_NAME`: the repository name in lowercase. It is the Kubernetes namespace and the
     project in the container registry.
   - `REGISTRY_HOST`: the [Harbor](https://goharbor.io/) registry the clusters pull images from.
   - `AGE_RECIPIENT_DEV`, `AGE_RECIPIENT_PROD`: needed only for Secrets kept in git, where the
     platform has no secret store (see [Secrets](#secrets)). The age public keys (recipients)
     of the project on the cluster that runs staging and pull request previews, and on the
     production cluster. Without them, leave the placeholders in `.sops.yaml` and drop the two
     variables from the command below.

   ```bash
   name=$(basename -s .git "$(git remote get-url origin)" | tr '[:upper:]' '[:lower:]')
   registry=registry.example.com        # container registry host
   age_dev=age1...                      # the project's key on the cluster that runs staging and previews
   age_prod=age1...                     # the project's key on the production cluster
   git grep -lz -e PROJECT_NAME -e REGISTRY_HOST -e AGE_RECIPIENT_DEV -e AGE_RECIPIENT_PROD -- ':!README.md' \
     | xargs -0 perl -pi -e "s/PROJECT_NAME/$name/g; s/REGISTRY_HOST/$registry/g; s/AGE_RECIPIENT_DEV/$age_dev/g; s/AGE_RECIPIENT_PROD/$age_prod/g"
   ```

The build workflow needs these repository or organisation secrets:

- `REGISTRY_USERNAME`, `REGISTRY_PASSWORD`: a registry account that can push, pull and list the
  project's images, and create the project on the first build.
- `ARGOCD_APP_ID`, `ARGOCD_APP_PRIVATE_KEY`: a GitHub App allowed to push to the deployed
  branches, so the tag commit passes branch protection.

### Secrets

Secrets live in the platform's secret store ([OpenBao](https://openbao.org/)), not in git. The
project has its own store on each cluster, and only the project's team can open it. Your platform
team has the address; sign in with your organisation account.

1. In the store of the cluster the overlay deploys to, create a key, for example `app`, with one
   property per value. `k8s/production/` reads the production cluster's store; `k8s/staging/`,
   `k8s/develop/` and pull request previews read the development cluster's.
2. List the key's name in that overlay's `apps.yaml`:

   ```yaml
   externalSecrets:
     - app
   ```

3. The platform makes a Kubernetes Secret `app` in the project's namespace, with the key's
   properties as its keys. Read it from the values file, where the chart takes a Secret's name
   (`secretKeyRef`, `existingSecret`).

Good to know:

- Create the key before you list it. A pod that needs a Secret which does not exist yet waits
  until it does.
- A change in the store reaches the Secret within minutes, but a running pod keeps the value it
  started with: restart the workload after a change.
- A name is lowercase letters, digits and hyphens. Some charts read a Secret by a fixed name (a
  data service's password, for example); give the key that name.
- Pull request previews run in staging's namespace and read the Secrets `k8s/staging/apps.yaml`
  lists. `k8s/feature/apps.yaml` lists none of its own.

#### Secrets in git (SOPS)

Use this only where the platform has no secret store for the cluster. Put Kubernetes Secrets in
`k8s/<overlay>/secrets/<name>.sops.yaml`, encrypt them, and set `secrets.enabled: true` in that
overlay's `apps.yaml`. The project has its own age key on each cluster, and `.sops.yaml` encrypts
each overlay to the key of the cluster it deploys to: `k8s/production/` to the production key,
`k8s/staging/`, `k8s/develop/` and `k8s/feature/` to the development one. Only your platform team
can add a key to the ArgoCD platform, so ask them for both recipients first and put them in
`.sops.yaml`:

```bash
sops --encrypt --in-place k8s/staging/secrets/app.sops.yaml
```

A file may hold only `apiVersion: v1`, `kind: Secret` objects in the project's namespace;
anything else fails the deployment. Never commit a decrypted file. A file encrypted for one
cluster does not decrypt on the other: one copied between `k8s/production/` and another overlay
needs `sops updatekeys <file>`, with a key that decrypts it.

## Troubleshooting

### On Windows

- Linting probably won't work directly with command `npm run lint` do it via lint-staged with command `npx lint-staged`.
  Don't worry per-commit hooks will work fine.
- In your code editor use LF all the time, otherwise there will be prettier errors when linting.
- If having LF in your editor is not enough, try this command "git config --global core.autocrlf false".More info here https://stackoverflow.com/questions/25724969/sourcetree-line-ending-issue
