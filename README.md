# Kubernetes Cluster Building and Application Deployment with Integrated Monitoring, Alerting, and Backup Systems
A complete, hands-on journey building a production-grade Kubernetes environment from bare metal to observability.

## Why This Project Exists

A lot of Kubernetes tutorials focus heavily on automation.

> We run a few scripts, the cluster comes online, and everything looks quick and magical, until something breaks. At that point, it becomes difficult to troubleshoot because you never really learned what happened underneath.
> 

So for this project, I took the opposite approach.

Instead of starting with automation, I first built everything manually to fully understand how each component works. After that, I automated the repetitive parts step by step.

The result is a production-style Kubernetes environment that I can confidently **deploy, monitor, troubleshoot, and recover** when problems happen.

---

## Project Overview

This repository is divided into four main parts (4 articles):
---

## Project Overview

This repository documents a four-part engineering series:

| Part | Focus | Key Technologies |
| --- | --- | --- |
| [1. Manual Building a K8s Cluster via kubeadm](https://github.com/DennisWu0/Manual-building-a-k8s-cluster-via-kubeadm) | Build a K8s cluster from scratch | kubeadm, Calico, MetalLB. |
| [2. Kubernetes from Zero to Automation with Ansible](https://github.com/DennisWu0/Kubernetes-from-Zero-to-Automation-with-Ansible/tree/main) | Automate cluster provisioning | Ansible. |
| [3. From Zero to Production: Deploying Open-Source Projects on K8s (Part 1)](https://medium.com/@vuhuy999999/running-real-open-source-applications-on-kubernetes-with-monitoring-and-alerting-part-1-930daba016b0) | Deploy real open-source apps | Ingress, cert-manager, NFS, TLS, Docker, PV, PVC. |
| [4. From Zero to Production: Building an Observability System in K8s (Part 2)](https://medium.com/@vuhuy999999/from-zero-to-production-building-an-observability-system-in-k8s-part-2-7e32259efdeb) | Monitor, alert, back up, and restore | Prometheus, Grafana, Blackbox Exporter, rsync. |

---

## Infrastructure Architecture
<div style="text-align: center;">
<img width="506" height="497" alt="螢幕擷取畫面 2026-04-18 211920" src="https://github.com/user-attachments/assets/b73014bf-cdb5-4387-8822-a0c0ad623b20" />
</div>

## Part 1: Manual Building a K8s Cluster via kubeadm

The goal of this section was simple:

> Understand every Kubernetes component by building the cluster manually with `kubeadm`.
> 

Instead of hiding everything behind scripts, I wanted to learn what each component does and why it matters.

### What I built

- 3-node cluster: 1 control plane + 2 workers, all on a bridged VM network
- Static IP assignment via Netplan so components can always find each other
- Hardened SSH (non-default port) and UFW firewall rules on every node

### Key steps and the reasoning behind each

**Disable swap** — Kubernetes scheduler relies on accurate memory metrics. Swap makes those metrics unreliable, so `kubelet` refuses to start if swap is on.

**Enable kernel modules** — `overlay` and `br_netfilter` allow the OS to handle bridge-filtered packets and container overlay filesystems, which pod networking depends on.

**Install containerd (not Docker)** — Since Kubernetes v1.24, Docker support was removed. `containerd` is lightweight and speaks the Container Runtime Interface (CRI) natively. One non-obvious config: set `SystemdCgroup = true` so containerd and Kubernetes agree on cgroup management.

**Fix the GPG key error** — The Kubernetes apt repo now uses a newer keyring format. The fix is to download `Release.key`, convert it with `gpg --dearmor`, and store it under `/etc/apt/keyrings/`.

**Install Calico over Flannel** — Flannel is simpler, but it uses VXLAN, which hides real pod IPs behind an overlay. This breaks MetalLB, because the load balancer cannot reach actual service endpoints. Calico with VXLAN disabled solves this cleanly. The MetalLB + Calico documentation was the key to resolving hours of debugging.

See the full guide here:

**Github:** [Manual Building a K8s Cluster via kubeadm](https://github.com/DennisWu0/Manual-building-a-k8s-cluster-via-kubeadm)

## Part 2: Ansible Automation

After building the Kubernetes cluster manually, the next step was automation.

But I did not want automation to become a black box.

The purpose of this section was:

> Automate repetitive work without hiding how Kubernetes actually works underneath.
> 

So instead of using fully automated cluster installers, I used Ansible to automate only the parts I already understood manually.

### Design decision: keep `kubeadm init` manual and use Ansible to automate the whole process

`kubeadm init` generates long, dynamic tokens and join commands that are difficult to parse reliably in Ansible. More importantly, being forced to read and copy this output reinforces understanding of the join mechanism. Everything else is automated; this step stays intentional.

### What I Learned from Automation

One thing I learned quickly is that automation does not remove complexity.

It only moves complexity somewhere else.

If the manual process is not fully understood first, debugging Ansible playbooks becomes extremely difficult because failures are hidden behind layers of abstraction.

Building manually first made troubleshooting automation much easier later on.

Read the full article here:

**Github:** [Kubernetes from Zero to Automation with Ansible](https://github.com/DennisWu0/Kubernetes-from-Zero-to-Automation-with-Ansible/tree/main)

## Part 3: Application Deployment

After the cluster itself was stable, I wanted to move beyond simple test containers.

The goal here was:

> Deploy real-world applications with persistent storage, TLS, and proper traffic routing.
> 

This section focused more on operating services reliably instead of just running Kubernetes itself.

### Applications deployed

| App | Purpose |
| --- | --- |
| [Linkding](https://github.com/sissbruecker/linkding) | Self-hosted bookmark manager |
| [Nextcloud](https://nextcloud.com/) | Private cloud storage (like Google Drive) |
| [Homepage](https://github.com/gethomepage/homepage) | Internal service dashboard |

### Architecture Overview

<img width="828" height="505" alt="螢幕擷取畫面 2026-05-14 012521" src="https://github.com/user-attachments/assets/ffb6f586-62c6-47b7-a5bb-d7b16d2de9d8" />


Our architecture is simple but effective, including 3 nodes:

- **Master Node**
- **Worker Node 1**
- **Worker Node 2**

### Deployment workflow

The deployment flow I follow most of the time:

<img width="1100" height="80" alt="1_6zU-w10cBrjItVfHxREk1w" src="https://github.com/user-attachments/assets/acc20893-b359-468d-b1d7-786190d7ed50" />


Once everything is wired correctly following the above deployment process, traffic flows from the client server will be like this:

**User → Domain Name → Public IP → Router → Ingress → Service → Pod**

### Why NFS for storage

Kubernetes pods are ephemeral. If a pod restarts, local data is gone. By mounting an NFS share from a dedicated server, data lives outside the cluster entirely. This also makes backup straightforward, you back up the NFS server, not individual pods.

### Notable challenge: TLS with a home router

Let's Encrypt uses an HTTP-01 challenge to verify domain ownership. In a home lab, this means port 80 must be forwarded from the router to the cluster's Ingress IP. Without this, the certificate request stays `pending` indefinitely. Once forwarded, certificates are issued automatically and renew without intervention.

Explore the complete guide here:

**Article:** [From Zero to Production: Deploying Open-Source Projects on K8s (Part 1)](https://medium.com/@vuhuy999999/running-real-open-source-applications-on-kubernetes-with-monitoring-and-alerting-part-1-930daba016b0)

## Part 4: Observability & Backup

Running applications is only part of operating infrastructure.

The real challenge is knowing:

- when something breaks
- why it broke
- whether data can be recovered afterward

So the goal of this section was:

> Build a monitoring and backup system that continues working even when nobody is watching.
> 

### Observability stacks

The monitoring stack included:

- Prometheus
- Grafana
- Blackbox Exporter

Together, they provided both internal metrics and external service monitoring.

**Why Blackbox Exporter?** Prometheus scrapes metrics that applications expose themselves. But "is this URL returning 200?" is not a metric any app exposes, it needs an external probe. Blackbox Exporter fills that gap.

**Alert rules per application (Linkding, Nextcloud, Homepage):**

- CPU usage threshold
- Memory usage threshold
- Service availability (HTTP probe)

If Linkding goes down at 1:25 AM, a Telegram message arrives within minutes.

### **Backup strategy:**

| Type | Frequency | Retention | Method |
| --- | --- | --- | --- |
| Full | Weekly (Sunday) | 8 weeks | rsync full copy |
| Incremental | Daily | 7 days | rsync `--link-dest` |

**Key design decisions:**

- `-link-dest` makes incremental backups efficient: unchanged files are hard-linked from the previous snapshot rather than copied. The result is versioned daily snapshots that use only the space of what actually changed.

A lock file (`/tmp/backup.lock`) prevents overlapping runs. An SSH connectivity check runs before any data transfer — if the backup server is unreachable, the job logs the error and exits cleanly rather than silently failing.

**Why I Used systemd Timers Instead of Cron**

Instead of cron jobs, I used systemd timers.

The main reasons were:

- better logging
- easier service management
- dependency control
- visibility through:

```
systemctl status
```

For infrastructure-related automation, systemd ended up feeling much more maintainable than traditional cron scheduling.

**Restore:** Restoration is intentionally simple: specify the backup directory, run the script, data is pulled back to a local restore path.

You can read the detailed article here:

**Article:** [From Zero to Production: Building an Observability System in K8s (Part 2)](https://medium.com/@vuhuy999999/from-zero-to-production-building-an-observability-system-in-k8s-part-2-7e32259efdeb)
