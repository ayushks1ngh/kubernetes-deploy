# kubernetes-deploy

Deploying NGINX on a Kubernetes (k3s) cluster running inside an [E2B](https://e2b.dev) sandbox.

## 1. Install the E2B CLI

```bash
npm i -g @e2b/cli
```

## 2. Authenticate

```bash
e2b auth login
```

Or use environment variables (get your keys from the E2B dashboard; never commit them):

```bash
export E2B_API_KEY=<your-e2b-api-key>
export E2B_API_TOKEN=<your-e2b-access-token>
```

## 3. Create the k3s sandbox

```bash
e2b sbx create k3s
```

This starts a sandbox from the `k3s` template and opens a shell in it.

## 4. Deploy NGINX (inside the sandbox)

```bash
git clone https://github.com/ayushks1ngh/kubernetes-deploy.git
cd kubernetes-deploy
kubectl apply -f k8s/
kubectl -n web rollout status deployment/nginx
```

## 5. Verify

```bash
curl http://localhost:30080
```

You should see "NGINX is running on Kubernetes".

## What gets deployed

[`k8s/nginx.yaml`](k8s/nginx.yaml) creates everything in a `web` namespace:

- **Deployment:** two NGINX pods that run as a normal user, with health checks and
  resource limits
- **ConfigMap:** the web page. After editing it, apply again and run
  `kubectl -n web rollout restart deployment/nginx`
- **Service:** opens the site on port 30080 of the node

These manifests work on any Kubernetes cluster, not only E2B. CI deploys them to a
temporary [kind](https://kind.sigs.k8s.io) cluster on every push and checks the page.

## Clean up

```bash
kubectl delete -f k8s/
```
