# End-to-End DevOps GitOps Repository

This repository holds the Kubernetes manifests for the Flask app from
<https://github.com/sbaransi/end-to-end-devops-project>.

Argo CD watches the `main` branch and keeps the cluster the same as this repository. Nobody runs `kubectl apply` for the app: a change here is a deployment.

## Layout

```text
ApplicationSet/
  systems-manifests.yaml                   # ONE ApplicationSet: one Argo CD Application per dev file
systems/
  <department>/<env>/<app>.yaml            # plain Kubernetes manifests (output of helm template)
  hr/
    dev/end-to-end-devops-project.yaml     # written by CI on every build
    qa/end-to-end-devops-project.yaml      # changed by pull request (promotion)
    prd/end-to-end-devops-project.yaml     # changed by pull request (promotion)
```

Each file is the output of `helm template` and holds the ConfigMap, Service, Deployment and Ingress of one app in one environment.
There is no Helm chart and no values file here: the chart and the per-environment values files
(`helmchart/values-dev.yaml`, `values-qa.yaml`, `values-prd.yaml`) live in the code repository.

## Environments

| | dev | qa | prd |
|---|---|---|---|
| File | `systems/hr/dev/end-to-end-devops-project.yaml` | `systems/hr/qa/...` | `systems/hr/prd/...` |
| Deployed by Argo CD | Yes, namespace `hr` | No (kept in Git only) | No (kept in Git only) |
| Replicas | 5 | 2 | 3 |
| CPU request / limit | 50m / 200m | 100m / 250m | 200m / 500m |
| Memory request / limit | 64Mi / 128Mi | 128Mi / 256Mi | 256Mi / 512Mi |
| Ingress host | `dev.devops.local` | `qa.devops.local` | `prd.devops.local` |
| Image | `sammybaransi537/end-to-end-devops-project` | same | same |
| Tag | Set by CI on every build | Changed by pull request | Changed by pull request |

All objects are named after the app: `end-to-end-devops-project-cm`, `-svc`, `-deploy`, `-ingress`.
Tags are CI build numbers (`gha-<run number>` from GitHub Actions, plain numbers from the old Jenkins),
so every environment points to one fixed image.

The lab runs on one kind cluster, so the ApplicationSet deploys only `dev`.
qa and prd are not deployed: they would land in the same namespace `hr` with the same object names and overwrite dev.
To deploy them, they need their own cluster (or their own namespace) first.

## ApplicationSet

`ApplicationSet/systems-manifests.yaml` uses a **Git files generator** on `systems/*/dev/*.yaml`:

- Every matching file becomes one Application named `<department>-<env>-<app>`,
  here `hr-dev-end-to-end-devops-project`.
- The Application deploys only that file (`directory.include`) into the namespace of the department (`hr`).
- Sync is automatic, with `prune` (delete what was removed from Git), `selfHeal` (undo manual changes in the cluster) and `CreateNamespace=true`.

To add another app, add a file such as `systems/hr/dev/<other-app>.yaml`. Argo CD creates `hr-dev-<other-app>` by itself.

Apply it once, after Argo CD is installed:

```bash
kubectl apply -f ApplicationSet/systems-manifests.yaml
kubectl get applicationsets,applications -n argocd
```

Argo CD checks this repository about every 3 minutes.

## How CI updates dev

After CI (GitHub Actions, or the old Jenkins pipeline) pushes a new image to Docker Hub, its last step:

1. checks out the code repository and this repository,
2. renders the chart:

   ```bash
   helm template end-to-end-devops-project helmchart \
     -f helmchart/values-dev.yaml \
     --set image=sammybaransi537/end-to-end-devops-project \
     --set tag=<build tag> \
     > systems/hr/dev/end-to-end-devops-project.yaml
   ```

3. commits `Deploy end-to-end-devops-project:<tag> to hr/dev`, but only if the file changed,
4. pushes to `main`.

Argo CD then updates the Deployment in `hr`, and Kubernetes replaces the pods with a rolling update. qa and prd are not touched.

CI pushes straight to `main` because that is the branch Argo CD watches. All manual changes go through a pull request.

## Promotion to qa or prd (pull request)

CI adds commits to `main`, so bring `dev` up to date first:

```bash
git switch dev
git pull
git merge --ff-only origin/main
git push origin dev
git switch -c feature/promote-qa
```

Render the qa file from the code repository with a tag that already works in dev
(checked out next to this repository):

```bash
helm template end-to-end-devops-project ../end-to-end-devops-project/helmchart \
  -f ../end-to-end-devops-project/helmchart/values-qa.yaml \
  --set image=sammybaransi537/end-to-end-devops-project \
  --set tag=<tag from dev> \
  > systems/hr/qa/end-to-end-devops-project.yaml
git diff                      # only the image line should change
```

Then:

```bash
git add systems/hr/qa/end-to-end-devops-project.yaml
git commit -m "Promote <tag> to qa"
git push -u origin feature/promote-qa
git switch dev
git merge --no-ff feature/promote-qa
git push origin dev
```

Open a pull request from `dev` to `main` on GitHub and merge it. For prd, do the same with `values-prd.yaml` and `systems/hr/prd/`.

## Check the deployment

```bash
kubectl get applications -n argocd
kubectl get deploy,pods,svc,endpoints,ingress -n hr
kubectl get deploy end-to-end-devops-project-deploy -n hr -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
curl -H "Host: dev.devops.local" http://127.0.0.1:8080/health
```

The namespace should have a ConfigMap, a Deployment with all pods Ready, a Service with one endpoint per pod, and an Ingress for `dev.devops.local`. The Ingress controller is on host port 8080 (see the code repository README).

"Synced" and "Healthy" in Argo CD are not enough on their own. Always check the pods, endpoints and the app's response too.
