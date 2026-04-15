# Simple Python + Docker + Kubernetes + Argo CD

## 1) Run Python locally
```bash
python app.py
```
Open: `http://localhost:8000`

## 2) Build and run Docker
```bash
docker build -t simple-python:latest .
docker run --rm -p 8000:8000 simple-python:latest
```
Open: `http://localhost:8000`

## 3) Run 3 pods in Kubernetes
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl get pods -l app=simple-python
```
You should see 3 pods (`replicas: 3`).

## 4) Argo CD
1. Push this folder to your Git repo.
2. Edit `argocd-app.yaml` and set your real `repoURL`.
3. Apply:
```bash
kubectl apply -f argocd-app.yaml
```
4. Check:
```bash
kubectl -n argocd get applications
```
