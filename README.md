# poc-k8s-krew-envsubst

## Objectives

A local learning PoC for substituting environment variables in Kubernetes manifests with the kubectl-envsubst Krew plugin. It is for local testing only, not production.

- Install Krew and the kubectl-envsubst plugin.
- Set environment variables on Windows, Linux, or macOS.
- Use prefixes instead of listing many variables in `--envsubst-allowed-vars`.
- Substitute the placeholders and apply the Nginx namespace, deployment, and service.
- Keep scope to plain variable substitution; YAML conditionals, loops, and default values are out of scope.
- Delete the applied resources when done.

## References

- [kubectl-envsubst](https://github.com/hashmap-kz/kubectl-envsubst)
- [Installing Krew](https://krew.sigs.k8s.io/docs/user-guide/setup/install/)

## Environment

Tested on Windows 10.0.26300:

- kubectl: v1.36.1
- Krew: v0.5.0
- kubectl-envsubst: 1.0.24

## Procedures

Run all commands from the repo root.

### 1. Install Krew on Windows

Run this in an Administrator PowerShell:

```powershell
Invoke-WebRequest -Uri "https://github.com/kubernetes-sigs/krew/releases/latest/download/krew.exe" -OutFile "$env:TEMP\krew.exe"
& "$env:TEMP\krew.exe" install krew
```

Add `%USERPROFILE%\.krew\bin` to your `PATH`, then open a new terminal.

### 2. Install Krew on Linux or macOS

```bash
(
  set -x; cd "$(mktemp -d)" &&
  OS="$(uname | tr '[:upper:]' '[:lower:]')" &&
  ARCH="$(uname -m | sed -e 's/x86_64/amd64/' -e 's/\(arm\)\(64\)\?.*/\1\2/' -e 's/aarch64$/arm64/')" &&
  KREW="krew-${OS}_${ARCH}" &&
  curl -fsSLO "https://github.com/kubernetes-sigs/krew/releases/latest/download/${KREW}.tar.gz" &&
  tar zxvf "${KREW}.tar.gz" &&
  ./"${KREW}" install krew
)
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
```

### 3. Install the kubectl-envsubst plugin

```bash
kubectl krew install envsubst
kubectl envsubst --version
```

Expected: `1.0.24`

### 4. Set environment variables on Windows

```powershell
$env:NAMESPACE_NAME = "nginx-ns"
$env:APP_NAME = "nginx"
$env:IMAGE_NAME = "nginx"
$env:IMAGE_TAG = "alpine"
```

### 5. Set environment variables on Linux or macOS

```bash
export NAMESPACE_NAME=nginx-ns
export APP_NAME=nginx
export IMAGE_NAME=nginx
export IMAGE_TAG=alpine
```

### 6. Handle many variables with prefixes

When manifests use many variables (around 50 or more), group them by prefix and use `--envsubst-allowed-prefixes` instead of listing every variable name:

```bash
kubectl envsubst apply -f manifests/ --dry-run=server --envsubst-allowed-prefixes=NAMESPACE_,APP_,IMAGE_
```

Expected: `deployment.apps/nginx created (server dry run)`, `namespace/nginx-ns unchanged (server dry run)`, `service/nginx-svc created (server dry run)`.

One shared prefix is enough. For example, rename all variables to start with `MY_` (`MY_NAMESPACE_NAME`, `MY_APP_NAME`, `MY_IMAGE_NAME`, `MY_IMAGE_TAG`) and pass `--envsubst-allowed-prefixes=MY_`. Keep the trailing underscore so names like `MYAPP` are not matched. Every allowed `MY_*` placeholder in the manifests must be set, or the command fails with an undefined variables error. Variables without the prefix are left unchanged.

This plugin only replaces plain variables. YAML conditionals, loops, and default values such as `${VAR:-fallback}` are not supported and are out of scope; use Kustomize or Helm for that logic.

You can also set the prefixes in an environment variable and drop the flag:

```bash
export ENVSUBST_ALLOWED_PREFIXES=NAMESPACE_,APP_,IMAGE_
```

```powershell
$env:ENVSUBST_ALLOWED_PREFIXES = "NAMESPACE_,APP_,IMAGE_"
```

### 7. Server dry-run the manifests

Run this in the same terminal after setting the variables:

```bash
kubectl envsubst apply -f manifests/ --dry-run=server --envsubst-allowed-vars=NAMESPACE_NAME,APP_NAME,IMAGE_NAME,IMAGE_TAG
```

Expected: `deployment.apps/nginx created (server dry run)`, `namespace/nginx-ns unchanged (server dry run)`, `service/nginx-svc created (server dry run)`.

### 8. Apply the manifests

```bash
kubectl envsubst apply -f manifests/ --envsubst-allowed-vars=NAMESPACE_NAME,APP_NAME,IMAGE_NAME,IMAGE_TAG
```

Expected: `deployment.apps/nginx created`, `namespace/nginx-ns unchanged`, `service/nginx-svc created`.

### 9. Delete the resources

```bash
kubectl delete deployment/nginx service/nginx-svc -n nginx-ns
```

Expected: `deployment.apps "nginx" deleted from nginx-ns namespace`, `service "nginx-svc" deleted from nginx-ns namespace`.
