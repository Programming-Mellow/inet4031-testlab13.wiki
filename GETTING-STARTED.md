### INET 4031 Lab 13 Overview

In Lab 12, you containerized a three-tier application: Apache, Flask, and MariaDB, using Docker and Docker Compose. Docker Compose is a solid tool for running multi-container workloads on a single machine. But it has a hard limitation: when something fails, it stays failed until you fix it manually.

This lab introduces **k3s**, a lightweight Kubernetes distribution built for environments exactly like your VM. Instead of telling your system how to run containers step by step, Kubernetes lets you declare what you want running, and then continuously works to keep reality matching that declaration. That model — called **desired state** — is the foundational concept behind the orchestration tools you will use throughout your career.

You are not starting from scratch. Your Lab 12 application is the foundation. By the end of this lab, your ticket dashboard will be running inside a Kubernetes cluster, and you will have seen Kubernetes automatically recover a deleted container with no manual intervention from you.

**Learning Objectives**

- Explain what desired state means and why Kubernetes enforces it continuously
- Install and verify a single-node k3s cluster on Ubuntu Server
- Translate Docker Compose concepts into Kubernetes Deployments, Services, and a PersistentVolumeClaim
- Use Kubernetes Secrets to manage credentials in place of a `.env` file
- Push container images to Docker Hub and reference them in manifests
- Deploy your three-tier application to k3s and verify it is accessible
- Demonstrate Kubernetes self-healing by deleting a pod and watching it recover

---

## Getting Started

This lab uses a new repository that builds on your Lab 12 work. You will clone the Lab 13 repo, bring your completed Lab 12 files into it, and work from there for the rest of the lab.

### Connect to Your VM

Open VSCode and use the Remote-SSH extension to connect to your Ubuntu Server VM. All commands in this lab are run on the VM, not your local machine.

### Clone the Lab 13 Repository

```bash
git clone https://github.com/Programming-Mellow/inet4031-lab13.git
cd inet4031-lab13
```

### Bring Over Your Lab 12 Work

Your Lab 12 application files are the foundation for this lab. Using the VSCode Remote-SSH file explorer, drag the following from your `inet4031-testlab12` folder into your new `inet4031-lab13` folder:

- `apache/`
- `app/`
- `README.md` — this will override the placeholder README already in the Lab 13 repo
- `.gitignore`

When you are done, your Lab 13 directory should look like this:

```
inet4031-lab13/
├── apache/              ← copied from Lab 12
├── app/                 ← copied from Lab 12
├── k8s/                 ← already here from the repo
│   ├── db-init-configmap.yaml
│   ├── db-deployment.yaml
│   ├── app-deployment.yaml
│   └── web-deployment.yaml
├── .gitignore
├── check-lab13.sh       ← already here from the repo
├── create-secret.sh     ← already here from the repo
└── README.md            ← copied from Lab 12, you will update this later
└── .gitignore           ← copied from Lab 12, you will update this later
```

### Stop Your Docker Compose Stack

k3s needs to claim networking rules and port 80 on your VM. Your Docker Compose stack will conflict with it if left running.

```bash
docker compose down 
docker ps
```
If you run `docker compose down` and it provides you an error or says that nothing is running, don't fret. This is to be expected if you just booted up your VM.

`docker ps` should return an empty list before you continue.

### Free Up Disk Space

k3s, your container images, and Kubernetes internals all consume disk space. Lab 12 left behind build cache and unused image layers that you no longer need. Clear them now to avoid running out of space mid-lab:

```bash
docker system prune -f
docker image prune -a -f
```

Then verify you have enough free space (you want at least 3–4GB available on your main partition):

```bash
df -h
```

Look at the row mounted on `/`. If `Avail` is below 3G, let us know before continuing.

### Install k3s

```bash
curl -sfL https://get.k3s.io | sh -
```

This downloads the k3s binary, installs it as a systemd service, and starts it. Give it about 60 seconds to fully initialize before running any `kubectl` commands.

### Configure kubectl Access

k3s installs `kubectl` automatically, but the configuration file it needs is owned by root. Copy it to your home directory and tell `kubectl` explicitly where to find it:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

> **Why the extra step?** k3s's built-in `kubectl` defaults to `/etc/rancher/k3s/k3s.yaml` even when `~/.kube/config` exists. Setting `KUBECONFIG` explicitly ensures your user-owned copy is always used instead.

> **VSCode users:** After running `source ~/.bashrc`, close and reopen your VSCode terminal (or disconnect and reconnect Remote-SSH) so the new environment variable is picked up. The `source` command only applies to the current session, new terminals won't have it until they load `.bashrc` fresh.

### Verify Your Installation

```bash
kubectl get nodes
```

Your node should show `Ready`. If it shows `NotReady`, wait 30 more seconds and try again. The system components are still starting.

```bash
kubectl get pods -A
```

You will see several pods running in the `kube-system` namespace. These are k3s internals: CoreDNS for cluster DNS, a local-path provisioner for storage, and Traefik as a built-in ingress controller. You do not need to interact with them directly, just confirm they are there.

