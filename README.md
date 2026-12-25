# GitOps demo deployment

This repository contains the Kubernetes manifests for the `webapp` demo.
Argo CD can track this repository and apply the manifests when they change.

## What gets deployed

- `deployment.yaml` runs two replicas of `haevnen/gitops-demo:1.0.0` on port 80.
- `service.yaml` exposes those pods inside the cluster as `webapp-svc` on port 8080.

## Demo an image update

Build and push a new version of the app image from the [argocd-app](https://github.com/Haevnen/argocd-app) repository:

```sh
cd ../argocd-app
docker build --build-arg DEMO_VERSION=1.1.0 -t haevnen/gitops-demo:1.1.0 .
docker push haevnen/gitops-demo:1.1.0
```

Then update the image tag in `dev/deployment.yaml`:

```yaml
image: haevnen/gitops-demo:1.1.0
```

Commit and push the manifest change. Argo CD will apply it according to the
sync policy configured for the Argo CD application. Once the new pods are
serving traffic, the page displays the new image version.

## View the page

With `kubectl` configured for the cluster, forward the service port:

```sh
kubectl port-forward service/webapp-svc 8080:8080
```

Open [http://localhost:8080](http://localhost:8080).

## Result

### 1. Bring up ArgoCD

![alt text](images/dev-deploy.png)

![alt text](images/dev-deploy-app.png)

### 2. Upgrade application

![alt text](images/dev-deploy-v2.png)

![alt text](images/dev-deploy-v2-app.png)

### 3. Manual update replicas number in remote and ArgoCD auto prune un-matching resource

![alt text](images/auto-remove.png)

### 4. Add configMap and printenv every 3 seconds

![alt text](images/add-configmap.png)

![alt text](images/printenv.png)

### 5. Update ConfigMap and check if it's reflected in pod

- It still showed the old value
![alt text](images/printenv.png)

- After restart the deployment. The values were up-to-dated
![alt text](images/image-1.png)