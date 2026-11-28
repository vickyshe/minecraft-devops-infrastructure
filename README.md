# Minecraft Server on Kubernetes

Self-hosted Minecraft Java Edition server, built step by step with DevOps tooling: container → Kubernetes → monitoring → CI/CD → cloud.

**Status:** Planning (v0.0.2) · **Type:** DevOps / Infrastructure

## Goals

- Build a custom container image (no third-party Minecraft images)
- Write Kubernetes manifests by hand
- Persist world data outside the container lifecycle
- Set up monitoring (Prometheus + Grafana)
- Automate image builds and deploys (GitHub Actions)
- Provision cloud infrastructure with Terraform
- Document incidents and troubleshooting

## Stack

| Area | Tool | Why |
|---|---|---|
| OS | Ubuntu on WSL2 (Windows 11) | Linux-native tooling; actual performance depends on WSL2 config |
| Containers | Podman | Daemonless, rootless, OCI-compliant, builds from Dockerfiles |
| Orchestration | Kubernetes + Minikube | Self-healing, declarative config, local cluster |
| Storage | Podman volumes / bind mounts → PVC | World data survives container/Pod recreation |
| Monitoring | Prometheus, Grafana | Metrics and dashboards |
| CI/CD | GitHub Actions, Docker Hub | Automated build, test, push, deploy |
| IaC | Terraform | Reproducible cloud infrastructure |
| Editor | VS Code + WSL | Dockerfiles, YAML, Bash, Git, docs |

## Roadmap

| # | Stage | Result |
|---|---|---|
| 1 | Architecture planning | Initial documentation |
| 2 | Dockerfile | Custom Minecraft image |
| 3 | Local run with Podman | Running server |
| 4 | Persistent storage (volume / bind mount) | World data persists |
| 5 | Kubernetes deploy | Pod + Service |
| 6 | Kubernetes storage | PersistentVolumeClaim |
| 7 | Monitoring | Prometheus + Grafana dashboard |
| 8 | CI/CD | Automated builds and deploys |
| 9 | Cloud (Terraform) | Remotely accessible server |
| 10 | Troubleshooting | Documented incidents and recovery procedures |

## Stage details

### 2–3. Image and local run (Podman)
1. Write a Dockerfile based on an official image with a JRE.
2. Install the official Minecraft server software.
3. Build the image with Podman.
4. Run the container, publishing TCP `25565` (Minecraft default).
5. Connect from the Minecraft client on Windows.

Rootless mode reduces risk but is not a complete security guarantee.

### 4, 6. Persistent storage
- **Local:** Podman volume or bind mount.
- **Kubernetes:** PersistentVolumeClaim.
- Must allow image updates without losing the world.
- Add a backup strategy: persistent storage is not a backup and does not protect against corruption.

### 5. Kubernetes deploy
1. Create a Minikube cluster.
2. Write manifests manually.
3. Deploy the server (compare Deployment vs StatefulSet; choose based on state handling).
4. Add a Service.
5. Test Pod recovery and world persistence after Pod recreation.

Run a single replica only: multiple Pods must not write to the same world.

**Service types to test:**
- `ClusterIP` — internal cluster access
- `NodePort` — local access via node port
- `LoadBalancer` — via `minikube tunnel` (does not give a public IP)
- `kubectl port-forward` — quick local testing

### 7. Monitoring
- **Prometheus:** CPU, memory, Pod status, restart counts, component availability.
- **Grafana:** custom dashboard for the server and infrastructure.
- **Optional:** Minecraft-specific metrics (e.g. player count), likely needs an exporter.

### 8. CI/CD (GitHub Actions + Docker Hub)
- **CI:** validate configs → build image → test → push to Docker Hub.
- **CD:** automate server updates → verify deploy → check health → define rollback procedure.
- Credentials go in GitHub Actions Secrets; never commit passwords or tokens.

### 9. Cloud and external access (Terraform)
- Choose a VPS/cloud provider (not selected yet).
- Provision VMs and network resources with Terraform.
- Requirements for public access:
  - public IP (or another networking solution)
  - open TCP port for Minecraft
  - firewall / security rules
  - restricted admin access
  - secure handling of secrets
- Test stability under multiple players, monitor resource usage, keep world data safe, define recovery procedures.

## Incident documentation

Each problem gets its own report:

| Field | Content |
|---|---|
| ID | Unique identifier |
| Description | What the issue is |
| Expected | Intended behavior |
| Actual | What happened |
| Investigation | Steps and diagnostics |
| Root cause | If identified |
| Resolution | What fixed it |
| Prevention | How to avoid recurrence |

Include commands, logs and screenshots where useful.

## Roadmap

Phase 1: Declarative setup
1. Write the Dockerfile for the Minecraft server image.
2. Write Kubernetes YAML manifests: Deployment/StatefulSet, Service, PVC.
3. Validate the manifests (dry run, kubectl apply --dry-run).
Phase 2: Local run on Linux VM
4. Build the image.
5. Start a local cluster (Minikube) and apply the manifests.
6. Verify the server starts and a client connects from the VM/host.
7. Test persistence: delete the Pod, confirm the world survives.
8. Test recovery: kill the Pod, confirm it restarts.
Phase 3: External access (VPS)
9. Choose a VPS provider and plan (RAM sized for Minecraft, at least 4 GB; public IPv4).
10. Provision the VPS (manually first; Terraform later).
11. Harden the VPS:
    1. SSH keys only, password login disabled
    2. non-root user
    3. firewall: allow only SSH and TCP 25565
    4. restrict SSH to your own IP if possible
12. Install the container runtime and Kubernetes (k3s or Minikube) on the VPS.
13. Deploy the same manifests from Phase 2 (this is the payoff of the declarative approach).
14. Expose the Service on 25565 (NodePort or LoadBalancer) and verify the connection from outside.
15. Let other people connect and test.
16. Check that no secrets or admin ports are exposed.