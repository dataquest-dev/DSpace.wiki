# DSpace 7 – Kubernetes
Download config files from https://dtqst.sharepoint.com/:f:/r/sites/FAL-CLARINDSpace/Shared%20Documents/General/[Kubernetes](https://dtqst.sharepoint.com/:f:/r/sites/FAL-CLARINDSpace/Shared%20Documents/General/Kubernetes?csf=1&web=1&e=QmNGmE)?csf=1&web=1&e=QmNGmE

## Current State

Application Pod (`dspace-deploy` Deployment) with 3 containers in ONE pod:
1. Angular UI (SSR) on container port 4000
2. REST API (Tomcat/Spring Boot) on container port 8080
3. Solr (standalone) on container port 8983

## Persistence:
- Postgres: PVC (5Gi) created automatically by the StatefulSet
- Solr: NOT persistent (emptyDir) – indexes rebuilt each restart

## Service Exposure:
- Single `dspace-service` (NodePort) mapping all three ports:
  - UI: NodePort 30400 → 4000
  - REST: NodePort 30808 → 8080 (API base path `/server`)
  - Solr: NodePort 31883 → 8983 (Solr admin UI base `/solr`)

## Config:
- `dspace-configmap.yaml` supplies `local.cfg`, Angular `environment.prod.ts`, and SSR `config.yml`
- `solr.server` points to `http://localhost:8983/solr` because Solr runs in the same pod
- CORS origins include the host reverse proxy port (81) and localhost dev values

## Deploy (from repo root or this folder)
```bash
./deploy.sh
kubectl get pods -n dspace -w
```
Wait until both pods show `Running` (Postgres + dspace-deploy). Give an extra 2–3 minutes after all container show Ready before testing to let migrations and indexing complete.

To verify Postgres persistence after a pod restart (note StatefulSet pod name `postgres-0`):
```bash
kubectl -n dspace delete pod postgres-0
kubectl -n dspace get pods -w
kubectl -n dspace get pvc | grep postgres-data
```

If you need to reset everything:
```bash
minikube delete
./deploy.sh
```

## Access Options
### A. Direct NodePort
Find the node IP:
```bash
minikube ip
```
Then:
- UI:   `http://<node-ip>:30400/`
- REST: `http://<node-ip>:30808/server/`
- Solr: `http://<node-ip>:31883/solr/`

### B. Host NGINX Reverse Proxy (Port 81 Consolidation)
Example snippet (adjust `<node-ip>`):
```nginx
upstream dspace_frontend { server <node-ip>:30400; }
upstream dspace_backend  { server <node-ip>:30808; }
upstream dspace_solr     { server <node-ip>:31883; }

server {
  listen 81;
  server_name dev-10.pc;

  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;

  location /        { proxy_pass http://dspace_frontend; }
  location /server/ { proxy_pass http://dspace_backend; }
  location /solr/   { proxy_pass http://dspace_solr/solr/; }
}
```

Browse:
```
http://dev-10.pc:81/
http://dev-10.pc:81/server
http://dev-10.pc:81/solr
```
