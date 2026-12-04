# Awesome-Bare-Metal-Cloud-Infrastructure

# Top Bare Metal Cloud Infrastructure Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Bare Metal Cloud Infrastructure

> 🌟 A curated directory of leading on-demand Bare Metal Cloud providers, dedicated single-tenant server platforms, open-source metal provisioning engines, Kubernetes bare-metal operators, and out-of-band BMC management toolkits for **Zero-Hypervisor Compute**, **Private Cloud Automation**, and **High-Performance GPU/AI Clusters**.

---

## 📌 Overview

As AI training clusters, latency-sensitive databases, custom hypervisors, and cloud-repatriation workloads demand predictable single-tenant hardware without noisy neighbors or virtualization overhead, **Bare Metal Cloud Infrastructure** bridges physical servers with cloud-style APIs, Terraform providers, and automated PXE/IPMI provisioning.

This repository tracks the end-to-end bare metal cloud stack:
- ☁️ **SaaS / Hosted Platforms**: Hyperscale bare metal instances (**AWS EC2 Bare Metal**, **Oracle Cloud Bare Metal**, **IBM Cloud Bare Metal**) and developer-first automated dedicated server clouds (**Equinix Metal**, **Vultr Bare Metal**, **OVHcloud**, **PhoenixNAP Bare Metal Cloud**, **Cherry Servers**, **Scaleway Dedibox**, **DigitalOcean**).
- 🛠️ **Open-Source GitHub Projects**: Self-hosted bare metal provisioning engines (**MAAS**, **Tinkerbell**, **OpenStack Ironic**, **Foreman**, **Netboot.xyz**), Kubernetes bare-metal lifecycle and load-balancing tools (**Metal3**, **Cluster API**, **Talos Linux**, **KubeVirt**, **MetalLB**, **Cilium**), and data-center DCIM/IPAM systems (**NetBox**, **Snipe-IT**).
- 📑 **Hardware & Out-of-Band Protocols**: Open hardware management standards (`IPMI`, `DMTF Redfish`, `PXE / iPXE`, `BGP Anycast`, `NVMe-oF`) enabling zero-touch server imaging, firmware control, and automated network provisioning.

---

## 📑 Table of Contents

- [💡 What is Bare Metal Cloud Infrastructure?](#-what-is-bare-metal-cloud-infrastructure)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Bare Metal Cloud Infrastructure?

| Layer / Concept | Architectural Scope | Primary Focus |
|:---|:---|:---|
| **On-Demand Bare Metal Cloud** | Single-Tenant Physical Servers via API | 🖥️ Dedicated physical CPU, RAM, NVMe, and GPU resources provisioned in minutes via REST API, CLI, or Terraform with zero hypervisor tax. |
| **Bare Metal Provisioning & DCIM** | PXE/iPXE Boot, Redfish/IPMI & Inventory | ⚙️ Automated OS imaging, RAID/BIOS configuration, switch VLAN automation, and physical rack/IPAM source-of-truth management. |
| **Cloud-Native Bare Metal (K8s)** | Immutable OS, MetalLB & KubeVirt | ☸️ Running Kubernetes directly on bare metal with BGP load balancing, declarative machine APIs, and optional VM workloads via KubeVirt. |

---

## 📊 Sector Overview & Market Dynamics

> The global Bare Metal Cloud market is valued at over **$11 billion** and is projected to exceed **$35 billion** over the coming decade, propelled by **AI/GPU cluster deployments**, **cloud repatriation** of predictable high-throughput databases, and **edge/telco 5G infrastructure**. While hyperscalers (**AWS Nitro**, **Oracle OCI**, **IBM Cloud**) deliver bare metal integrated into proprietary VPC fabrics, independent cloud providers (**Vultr**, **OVHcloud**, **Cherry Servers**, **PhoenixNAP**, **Scaleway**) compete on transparent bandwidth pricing, hourly/monthly flexibility, and open-source automation compatibility (**Terraform**, **Talos**, **Cluster API**).

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Bare Metal Cloud and on-demand dedicated server platforms. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Hardware & Provisioning Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[AWS EC2 Bare Metal](https://amazon.com)** | **~$2.3T+ Market Cap** (NASDAQ: AMZN; $100B+ AWS annual revenue run rate) | ☁️ Nitro-powered `.metal` instances offering direct hardware access alongside full AWS VPC, EBS, EFA, and IAM integration. | Intel Xeon, AMD EPYC, AWS Graviton ARM, Trainium/Inferentia, NVIDIA GPUs | **~$0.50+/hour** (Starts ~$0.53/hr for `c6g.metal` Graviton; ~$1.80+/hr for x86 `.metal`) | **No free bare metal tier**; AWS Free Tier applies only to small virtualized (`t2.micro`/`t3.micro`) instances |
| **[Oracle Cloud Bare Metal Compute](https://oracle.com)** | **~$400B+ Market Cap** (NYSE: ORCL; $53B+ Oracle annual revenue) | 🔴 High-performance bare metal shapes featuring off-box DPU network virtualization, RDMA over Converged Ethernet (RoCEv2), and custom OS images. | AMD EPYC, Intel Xeon, Ampere Altra ARM, NVIDIA H100/H200/B200 GPU clusters | **~$0.50+/hour** (Starts ~$0.54/hr for Ampere A1 80-core bare metal; ~$1.28/hr for EPYC) | **$300 in free credits for 30 days** (can be applied toward eligible bare metal shapes; Always Free is VM-only) |
| **[IBM Cloud Bare Metal Servers](https://ibm.com)** | **~$200B+ Market Cap** (NYSE: IBM; $62B+ annual revenue) | 🔷 Single-tenant hourly and monthly bare metal servers with customizable RAID, IPMI out-of-band access, and automated VLAN/firewall integration. | Intel Xeon Scalable, NVIDIA GPUs, up to 4TB RAM, local NVMe/SSD arrays | **~$0.30+/hour** (~$150+/month for entry Xeon configurations; hourly or monthly billing) | **$200 free credit** for new IBM Cloud accounts (usable on hourly bare metal deployments) |
| **[Equinix Metal](https://equinix.com)** *(Note: Sunset / Transitioning)* | **~$90B+ Market Cap** (NASDAQ: EQIX; $8.5B+ annual revenue) | ⚠️ *Note: Equinix announced the wind-down/sunset of Equinix Metal (targeted June 2026) in favor of private colocation & partner bare metal ecosystems.* | Automated API-driven x86/ARM servers with BGP, Layer 2 networking, and Fabric interconnection | **Legacy ~$0.50–$1.50+/hour** (On-demand & reserved hardware; migrating customers to colocation/partners) | **Not accepting new public self-serve signups** due to service retirement |
| **[Vultr Bare Metal](https://vultr.com)** | **Bootstrapped / Profitable** ($1B+ valuation benchmark; 32+ global data centers) | ⚡ Instant API-provisioned bare metal servers across 32 global regions with full root access, BGP announcements, VPC 2.0, and zero hypervisor overhead. | Intel Xeon E/Scalable, AMD EPYC, NVIDIA H100/A100/L40S GPUs, NVMe RAID | **$120/month** ($0.179/hour for entry Intel Xeon E-2286G, 32GB RAM, 2x480GB SSD) | **No permanent free tier**; periodic **$100–$300 promotional trial credits** for new accounts |
| **[OVHcloud Bare Metal](https://ovhcloud.com)** | **~€1.5B+ Market Cap** (EPA: OVH; €1B+ annual revenue) | 🌍 Global bare metal leader offering anti-DDoS protection, vRack private networking, IPMI/KVM-over-IP, and unmetered bandwidth across Rise, Advance, and Scale lines. | AMD EPYC, Intel Xeon, Ryzen, NVIDIA GPUs, high-capacity storage servers | **~$45–$65/month** (Rise series entry Xeon/EPYC; hourly options from ~$0.15/hr) | **No permanent free tier**; occasional startup credits via **OVHcloud Startup Program** |
| **[DigitalOcean (Paperspace / GPU Bare Metal)](https://digitalocean.com)** | **~$3.5B+ Market Cap** (NYSE: DOCN; $780M+ annual revenue) | 💧 Developer-friendly cloud platform offering dedicated CPU Droplets and single-tenant bare metal NVIDIA GPU nodes (via Paperspace acquisition). | Dedicated vCPU Droplets & Bare Metal NVIDIA H100/H200/A100 GPU servers | **~$42/month** (Dedicated CPU virtual instances); **~$2.99+/GPU-hour** for bare metal GPU nodes | **$200 free credit for 60 days** for new DigitalOcean accounts |
