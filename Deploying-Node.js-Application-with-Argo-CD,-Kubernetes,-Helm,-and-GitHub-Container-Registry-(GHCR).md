# Deploying Node.js Application with Argo CD, Kubernetes, Helm, and GitHub Container Registry (GHCR)

This guide provides a step-by-step approach to deploying a Node.js application using **Argo CD**, **Kubernetes**, **Helm**, and **GitHub Container Registry (GHCR)**. The CI/CD pipeline leverages **GitHub Actions** for automation.

---

## Prerequisites

Ensure the following tools are installed and configured:

1. [Kubernetes](https://kubernetes.io/docs/setup/) - Cluster environment.
2. [Helm](https://helm.sh/docs/intro/install/) - Kubernetes package manager.
3. [Argo CD](https://argo-cd.readthedocs.io/en/stable/getting_started/) - Continuous delivery tool.
4. [Docker](https://docs.docker.com/get-docker/) - For building container images.
5. [GitHub Personal Access Token (PAT)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) - Required for authenticating with GHCR.

---

## 1. Dockerize Node.js Application and Push to GHCR

### 1.1. Create a Dockerfile

At the root of your Node.js project, create a `Dockerfile`:

```dockerfile
# Base image
FROM node:18-alpine AS base
WORKDIR /app
COPY package*.json ./
EXPOSE 3000

# Build stage
FROM base AS builder
WORKDIR /app
COPY . .
RUN npm ci
RUN npm run build

# Production stage
FROM base AS production
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./package.json
COPY --from=builder /app/public ./public

USER node
CMD ["npm", "start"]
```

**Notes:**

- This Dockerfile uses a multi-stage build approach for optimized image size.
- The `production` stage is configured for running a production-ready Next.js application.

---

### 1.2. Build and Test Docker Image Locally

Build the Docker image:

```sh
docker build -t <image-name>:<tag> .
```

Run the Docker container locally to test:

```sh
docker run -p 3000:3000 <image-name>:<tag>
```

- Access the application at `http://localhost:3000`.
- Stop the container using `Ctrl + C`.

---

### 1.3. GitHub Actions Workflow for CI/CD

Create a GitHub Actions workflow in `.github/workflows/docker-publish.yml`:

```yaml
name: Build and Push Docker Image to GHCR

on:
  push:
    branches:
      - main

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: "18"

      - name: Install Dependencies
        run: npm ci

      - name: Build Application
        run: npm run build

      - name: Log in to GHCR
        uses: docker/login-action@v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GHCR_PAT }}

      - name: Build Docker Image
        run: |
          IMAGE_TAG=$(echo ${{ github.sha }} | cut -c1-7)
          docker build . --target production --tag ghcr.io/${{ github.repository }}:$IMAGE_TAG

      - name: Push Docker Image
        run: |
          IMAGE_TAG=$(echo ${{ github.sha }} | cut -c1-7)
          docker push ghcr.io/${{ github.repository }}:$IMAGE_TAG
```

**Notes:**

- Replace `<image-name>` and `<tag>` as needed.
- Ensure your PAT is saved as a GitHub secret named `GHCR_PAT`.

---

## 2. Setting Up Helm Chart

### 2.1. Initialize Helm Chart

Generate a new Helm chart:

```sh
helm create <chart-name>
```

- Delete all files inside the `templates` folder to start from scratch.

---

### 2.2. Define Deployment

`templates/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: { { .Values.appName } }
spec:
  replicas: 1
  selector:
    matchLabels:
      app: { { .Values.appName } }
  template:
    metadata:
      labels:
        app: { { .Values.appName } }
    spec:
      containers:
        - name: node-app
          image: "{{ .Values.image.repo }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 3000
      imagePullSecrets:
        - name: ghcr-secret
```

---

### 2.3. Define Service

`templates/service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: { { .Values.serviceName } }
spec:
  type: NodePort
  selector:
    app: { { .Values.appName } }
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
```

---

---

### 2.4. Define Secret

`templates/secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ghcr-secret
type: kubernetes.io/dockerconfigjson
data:
  .dockerconfigjson: { { .Values.ghcrsecret } }
```

---

## 3. Initialize Argo CD and Deploy

### 3.1. Access Argo CD

```sh
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

- Access Argo CD UI at `https://localhost:8080`.

### 3.2. Log in to Argo CD

```sh
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

### 3.3. Connect Helm Repository

- Go to **Settings > Repositories** in Argo CD UI.
- Add your Helm repository using your GitHub PAT.

### 3.4. Create GHCR Secret

```sh
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<PAT> \
  --docker-email=<email>
```

---

### 3.5. Grab the Secret String

```sh
kubectl get secret ghcr-secret -o jsonpath='{.data.*}'
```

- use this string to login to Argocd
- default user name is admin

---

## 4. Automate Image Tag Update with GitHub Actions

Add this section to the GitHub Actions workflow to auto-update the image tag in the Helm chart:

```yaml
- name: Clone Helm Chart Repository
  uses: actions/checkout@v4
  with:
    repository: <github-username>/<helm-repo-name>
    token: ${{ secrets.GHCR_PAT }}
    path: <helm-directory>

- name: Update Helm chart image tag
  run: |
    IMAGE_TAG=$(echo ${{ github.sha }} | cut -c1-7)
    sed -i "s|tag:.*|tag: $IMAGE_TAG|" helmapp/values.yaml

- name: Commit and push changes
  run: |
    cd helmapp
    git config user.name "GitHub Actions"
    git config user.email "actions@github.com"
    git add values.yaml
    git commit -m "Update image tag to $IMAGE_TAG"
    git push
```

---

## 5. Final Notes

- Argo CD will automatically detect changes and sync the application.
- You can manually sync the deployment using the **Sync** button in Argo CD UI.
