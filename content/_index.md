---
title: "Nstance Next-Gen VM Auto-Scaler"
description: "Nstance is a next-gen VM auto-scaler for AWS, Google Cloud, and Proxmox with (optional) Kubernetes support"
layout: hextra-home
---

{{< hextra/hero-badge >}}
  Open Source, Apache 2.0 licensed
{{< /hextra/hero-badge >}}

{{< hextra/hero-headline style="margin-top: 1.5rem; margin-bottom: 0.5rem;" >}}
  Next-gen VM auto-scaler
{{< /hextra/hero-headline >}}

{{< hextra/hero-subtitle style="font-size: 2rem; color: #4b5563; margin-bottom: 0.75rem;" >}}
  for AWS, Google Cloud, and Proxmox
{{< /hextra/hero-subtitle >}}

{{< hextra/hero-subtitle style="margin-bottom: 2.5rem; max-width: 50rem;" >}}
  A faster alternative to traditional Auto-Scaling Groups (ASGs), replacing glue scripts and complexity with a VM provisioner integrated with certificate issuance, secrets management, health monitoring, instance expiry, and more.
{{< /hextra/hero-subtitle >}}

{{< hextra/hero-button text="Get Started" link="/docs/getting-started" style="margin-bottom: 2rem;" >}}

{{< hextra/feature-grid >}}
  {{< hextra/feature-card
    title="Faster Instance Scaling"
    subtitle="Provision Kubernetes nodes faster than traditional bootstrap and certificate workflow methods."
  >}}
  {{< hextra/feature-card
    title="Not Just for Kubernetes"
    subtitle="Agnostic design for any workload e.g. Docker Compose VMs, NAT gateways, and more."
  >}}
  {{< hextra/feature-card
    title="Multi-Cloud & Hybrid-Cloud"
    subtitle="Supports public cloud (AWS, Google Cloud) and on-prem/private cloud (Proxmox VE)."
  >}}
  {{< hextra/feature-card
    title="Self Healing & Instance Expiry"
    subtitle="Automatic detection and replacement of unhealthy instances. Automatic rotation with configurable expiry."
  >}}
  {{< hextra/feature-card
    title="Built-in CA"
    subtitle="Integrated certificate authority for fast and secure certificate issuance and renewal/rotation."
  >}}
  {{< hextra/feature-card
    title="Spot Instance Support"
    subtitle="With Kubernetes node draining and termination handling."
  >}}
  {{< hextra/feature-card
    title="Kubernetes Auto-Scaling"
    subtitle="Nstance includes its own Operator and CRDs which enables integration with the Cluster Autoscaler via Cluster API."
  >}}
  {{< hextra/feature-card
    title="On-Demand Instances"
    subtitle="Using Kubernetes Pod annotations, the Nstance Operator will create a new dedicated VM for the lifetime of the Pod."
  >}}
  {{< hextra/feature-card
    title="Multi-Tenancy"
    subtitle="Run one or more Kubernetes clusters with isolation on each Nstance cluster."
  >}}
{{< /hextra/feature-grid >}}
