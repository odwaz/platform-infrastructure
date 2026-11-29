# Runbook: build, bootstrap and tear down an app stack

How an environment built from `modules/app-stack` is brought up from nothing, handed to Argo CD, and torn down
again while keeping its images. It applies to every app; the values that differ per app are listed in the app's own
section of the GitOps repository ([odwadev/deployments](https://github.com/odwadev/deployments) README).

Commands are bash. On a Windows machine they run in WSL Ubuntu; Windows-only tools are reached through `.exe`
interop (`aws.exe`, `clip.exe`).

## Values

| Placeholder | Meaning | Example form |
|---|---|---|
| `<stack>` | Terraform Cloud workspace, cluster and resource name prefix | `<app>-<env>` |
| `<region>` | The stack's region | `af-south-1` |
| `<account>` | AWS account ID | `095792718121` |
| `<profile>` | AWS CLI profile of `admin_principal_arn`, the identity given cluster-admin | the admin user's profile |
| `<namespace>` | The app's Kubernetes namespace | `<app>` |
| `<db-secret>` | The Secret holding the database password, key `password` | `<app>-db` |
| `<overlay>` | The environment's overlay in the GitOps repository | `<app>/<env>` |
| `<cluster-dir>` | The cluster's folder in the GitOps repository | `argocd/clusters/<stack>` |
| `<app-repo>` | The app's source repository | `<owner>/<app>` |

## 1. One-time setup

Done once per workstation, AWS account or app; a rebuild skips it.

### Workstation

```bash
sudo apt-get update && sudo apt-get install -y skopeo jq
sudo snap install aws-cli --classic && sudo snap install kubectl --classic
```

GitHub CLI from <https://cli.github.com/packages>. Sign in with package read access; WSL has no desktop keyring, so
the token is stored in a file readable only by you:

```bash
gh auth login -h github.com -p https -w -s read:packages --insecure-storage
chmod 600 ~/.config/gh/hosts.yml
```

### AWS identity

Use the identity named in the stack's `admin_principal_arn`, never root: only that identity is a cluster admin. On
WSL, borrow the Windows CLI's credentials instead of copying keys:

```bash
aws configure set credential_process "sh -c 'cd /mnt/c && aws.exe configure export-credentials --format process'" --profile <profile>
aws configure set region <region> --profile <profile>
echo 'export AWS_PROFILE=<profile>' >> ~/.bashrc && export AWS_PROFILE=<profile>
aws sts get-caller-identity --query Arn --output text
```

Enable an opt-in region once per account: `aws account enable-region --region-name <region>`.

### Terraform Cloud

1. Add the workspace to `local.workspaces` in `account/main.tf` (region, `managed_by`, `least_privilege = true`)
   and apply the `account` workspace. It creates the run role `tfc-<stack>`.
2. Create workspace `<stack>`: version control on this repository, working directory `projects/<app>/<env>`,
   trigger pattern `projects/<app>/<env>/**/*`, manual apply. Variables:

   | Category | Key | Value |
   |---|---|---|
   | Environment | `TFC_AWS_PROVIDER_AUTH` | `true` |
   | Environment | `TFC_AWS_RUN_ROLE_ARN` | `arn:aws:iam::<account>:role/tfc-<stack>` |
   | Terraform | `db_password` | generated, sensitive, also kept in your password manager |
   | Terraform | `api_allowed_cidrs` | `["<your IP>/32"]`, **HCL** ticked |
   | Terraform | `admin_principal_arn` | the ARN of `<profile>` |

   Generate the password without displaying it: `openssl rand -base64 32 | tr -dc 'A-Za-z0-9' | head -c 24 | clip.exe`.

### The app repository

- Repository variables for the image workflow: `ECR_PUSH_ROLE_ARN` (output `github_ci_role_arn`), `AWS_REGION`,
  `ECR_REPOSITORY_PREFIX` (`<stack>`).
- When `gh api repos/<app-repo>/actions/oidc/customization/sub` shows `use_immutable_subject: true`, the project
  must set `github_subject_prefix` to its `sub_claim_prefix` (see the README, "Adding an application").

### Argo CD's GitHub token

One fine-grained token serves every cluster's Argo CD: owner `odwadev`, repositories `deployments` and
`agent-orchestrator`, repository permissions **Contents: Read-only** and **Actions: Read and write**, 90 days. Set
both permissions when creating it; the summary must read "Read access to metadata and contents; Read and Write
access to actions". Keep it in your password manager and replace it before it expires, on every cluster.

## 2. Build or rebuild

### Step 1 · Build the stack

```bash
curl -s https://checkip.amazonaws.com
```

`api_allowed_cidrs` must hold that IP. Then the workspace → Start new run → Plan and apply. A first build adds every
resource; a rebuild after the teardown below adds the network, cluster and database and changes nothing in ECR.

### Step 2 · Connect and add the storage class

```bash
aws eks update-kubeconfig --name <stack> --region <region> --profile <profile>
kubectl config use-context arn:aws:eks:<region>:<account>:cluster/<stack>
kubectl get nodes
gh api -H "Accept: application/vnd.github.raw" repos/odwaz/platform-infrastructure/contents/modules/app-stack/cluster/storageclass-gp3.yaml | kubectl apply -f -
```

A fresh cluster runs only `kube-system` until step 5.

### Step 3 · Check the database address

```bash
aws rds describe-db-instances --region <region> --db-instance-identifier <stack>-postgres --query 'DBInstances[0].Endpoint.Address' --output text
```

An RDS address is the instance name plus an ID fixed per account and region, so a rebuild keeps it. It must match
the address in `<overlay>/kustomization.yaml`; only a new name or region needs a pull request there.

### Step 4 · Images in ECR (first build only)

Every build of the app pushes its images to ECR, and the teardown below keeps ECR, so this is needed only when ECR is
new or was emptied. It copies the tags the overlay references from GHCR, registry to registry, same digests:

```bash
gh auth token | skopeo login ghcr.io -u <github user> --password-stdin
aws ecr get-login-password --region <region> | skopeo login <account>.dkr.ecr.<region>.amazonaws.com -u AWS --password-stdin
gh api -H "Accept: application/vnd.github.raw" repos/odwadev/deployments/contents/<overlay>/kustomization.yaml \
  | awk '/- name: ghcr.io/{src=$3} /newName:/{dst=$2} /newTag:/{print src":"$2, dst":"$2}' \
  | while read -r src dst; do skopeo copy "docker://$src" "docker://$dst"; done
```

It runs over the workstation's upload, so a home connection makes it slow.

### Step 5 · Argo CD, secrets, hand over to Git

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd wait --for=condition=available deployment --all --timeout=300s
```

Load Argo CD's token (hidden prompt); both checks must print 200 before the Secrets are created:

```bash
read -rsp 'GitHub token: ' T; echo
curl -s -o /dev/null -w 'deployments: %{http_code}\n' -H "Authorization: Bearer $T" https://api.github.com/repos/odwadev/deployments/contents/README.md
curl -s -o /dev/null -w 'orchestrator: %{http_code}\n' -H "Authorization: Bearer $T" https://api.github.com/repos/odwadev/agent-orchestrator/actions/workflows/deploy.yml
kubectl -n argocd create secret generic repo-deployments --from-literal=type=git --from-literal=url=https://github.com/odwadev/deployments.git --from-literal=username=<github user> --from-literal=password="$T" --dry-run=client -o yaml | kubectl label --local -f - argocd.argoproj.io/secret-type=repository -o yaml | kubectl apply -f -
kubectl -n argocd create secret generic argocd-notifications-secret --from-literal=orchestrator-dispatch-token="$T" --dry-run=client -o yaml | kubectl apply -f -
unset T
```

The app's namespace and database password (the workspace's `db_password`, hidden prompt). The namespace is created
by hand only so the Secret exists before the app starts; Argo CD adopts it from the overlay:

```bash
kubectl create namespace <namespace>
read -rsp 'db_password: ' P; echo; kubectl -n <namespace> create secret generic <db-secret> --from-literal=password="$P"; unset P
```

Hand the cluster to Git. This is the only manifest applied by hand; the root Application creates the cluster's
Applications from `<cluster-dir>/apps/`, and those apply everything else from the GitOps repository:

```bash
gh api -H "Accept: application/vnd.github.raw" repos/odwadev/deployments/contents/<cluster-dir>/root.yaml | kubectl apply -f -
```

### Step 6 · Healthy

```bash
kubectl -n argocd get applications
kubectl -n <namespace> get pods
```

Every Application **Synced, Healthy** within about 10 minutes. On the way an app may show OutOfSync while CRDs
install, then Progressing while blue/green promotes.

Argo CD's UI: `kubectl -n argocd port-forward svc/argocd-server 8443:443`, https://localhost:8443, user `admin`,
password from `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo`.
Change it in User Info, then delete that Secret.

## 3. Tear down, keeping ECR

### Step 1 · Remove the app first

Volumes the cluster created (a StatefulSet's PersistentVolumeClaims) are not Terraform's and survive a destroy.
Delete them while the cluster can:

```bash
kubectl -n argocd scale statefulset argocd-application-controller --replicas=0
kubectl delete namespace <namespace> --wait --timeout=300s
aws ec2 describe-volumes --region <region> --filters Name=tag-key,Values=kubernetes.io/created-for/pvc/name --query 'Volumes[].VolumeId' --output text
```

The last command must print nothing.

### Step 2 · Targeted destroy

Terraform Cloud's UI has no resource targeting, so the run is created through its API with a short-lived user token
(Account settings → Tokens, expiry 1 day; delete it afterwards):

```bash
read -rsp 'Terraform Cloud token: ' TFC; echo
W=$(curl -s -H "Authorization: Bearer $TFC" https://app.terraform.io/api/v2/organizations/devwork/workspaces/<stack> | jq -r .data.id); echo "workspace: $W"
curl -s -H "Authorization: Bearer $TFC" -H "Content-Type: application/vnd.api+json" -X POST https://app.terraform.io/api/v2/runs \
  -d '{"data":{"type":"runs","attributes":{"is-destroy":true,"message":"Tear down, keep ECR","target-addrs":["module.app.module.networking","module.app.module.eks","module.app.module.rds"]},"relationships":{"workspace":{"data":{"type":"workspaces","id":"'"$W"'"}}}}}' | jq -r '.data.id // .errors'
unset TFC
```

In the workspace, open the run "Tear down, keep ECR". Confirm only when every resource destroyed is under
`module.app.module.networking`, `module.app.module.eks` or `module.app.module.rds`, and nothing named
`aws_ecr_repository`, `github_ci_role` or `external_pull` is listed.

### Step 3 · Check

```bash
aws eks list-clusters --region <region> --query clusters --output text
aws rds describe-db-instances --region <region> --query 'DBInstances[].DBInstanceIdentifier' --output text
aws ec2 describe-nat-gateways --region <region> --filter Name=state,Values=pending,available --query 'NatGateways[].NatGatewayId' --output text
aws ecr describe-repositories --region <region> --query "repositories[?starts_with(repositoryName, '<stack>/')].repositoryName" --output text
```

The first three print nothing; the last lists the stack's repositories, which keep their images.

## 4. Troubleshooting

| You see | Cause | Fix |
|---|---|---|
| `kubectl`: `TLS handshake timeout` | Your public IP changed; the API only accepts `api_allowed_cidrs` | Set the variable to the current IP, Plan and apply: **1 to change** |
| `kubectl`: `the server has asked for the client to provide credentials` | The AWS identity is not `admin_principal_arn` (for example root) | `aws sts get-caller-identity --profile <profile>`, then step 2's `update-kubeconfig` |
| Terraform Cloud: `AccessDenied` / `not authorized` | The least-privilege run role lacks an action | `aws sts decode-authorization-message --encoded-message '…'`, add the action to `account/stack.tf` |
| Image workflow: `Not authorized to perform sts:AssumeRoleWithWebIdentity` | The push role trusts another OIDC subject than the repository sends | Set `github_subject_prefix` (see "The app repository"), then rerun the failed jobs |
| skopeo: `Your Authorization Token is invalid` | The ECR password came from another region, or `aws` failed and sent an empty one | Rerun the ECR login with `--region <region>` |
| Token check: `deployments: 403` | The token lacks Contents: Read-only | Create a new token with both permissions set at creation |
| Cluster Healthy, no verdict run, no promotion | The cluster's notifications token is expired or revoked (controller log `401 Bad credentials`) | Load a valid token into `argocd-notifications-secret`, then `kubectl -n argocd annotate application <app> notified.notifications.argoproj.io-` |
| Argo CD Application `Unknown` / `repository not found` | `repo-deployments` missing or its token expired | Rerun step 5's token section |
| apt: `Could not get lock … (unattended-upgr)` | Ubuntu's updater is running | `sudo tail --pid=<PID> -f /dev/null`; never delete the lock |
