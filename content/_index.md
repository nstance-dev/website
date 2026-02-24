---
title: "Nstance"
description: "Nstance is a next-gen VM auto-scaler for AWS, Google Cloud, and Proxmox with (optional) Kubernetes support"
---

# Nstance

Nstance is a next-gen VM auto-scaler for AWS, Google Cloud, and Proxmox with (optional) Kubernetes support.

Nstance is a faster alternative to traditional Auto-Scaling Groups (ASGs), and replaces the "glue" scripts with a VM provisioner integrated with certificate issuance, secrets management, health monitoring, scaling, and instance rotation/expiry, and more.

Key features:

- **Fast instance scaling** — provision Kubernetes nodes without the delay of traditional bootstrap and certificate workflows.
- **Cloud-agnostic** — supports public cloud (AWS, Google Cloud) and on-prem/private cloud (Proxmox VE).
- **Not just for Kubernetes** — agnostic design for any workload: Docker Compose VMs, NAT gateways, and more.
- **Built-in CA** — integrated certificate authority for fast and secure certificate issuance and renewal/rotation.
- **Self-healing** — automatic detection and replacement of unhealthy instances.
- **Spot instance support** — automatic draining and termination handling.

[Get Started →](/quickstart/)
