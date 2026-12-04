# Awesome-Bare-Metal-Cloud-Infrastructure

## Top Bare Metal Cloud Infrastructure Ecosystem

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Bare Metal Cloud Infrastructure Banner" width="100%" />
</p>

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Bare-Metal-Cloud-Infrastructure/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Bare-Metal-Cloud-Infrastructure?style=social" alt="GitHub_Stars" /></a>
<a href="https://github.com/ishandutta2007/Awesome-Bare-Metal-Cloud-Infrastructure/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Bare-Metal-Cloud-Infrastructure?style=social" alt="GitHub Forks" /></a>
<a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=flat-square" alt="Contributions Welcome" /></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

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

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Category | Description & Bare Metal Capabilities |
|:---|:---|:---|:---|
| **[cilium/cilium](https://github.com/cilium/cilium)** | [![Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers) | 🌐 eBPF Networking & BGP | eBPF-based networking, observability, and security for Kubernetes with native BGP control plane and bare-metal LoadBalancer IPAM. |
| **[netbox-community/netbox](https://github.com/netbox-community/netbox)** | [![Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers) | 🗄️ DCIM & IPAM | The premier open-source Data Center Infrastructure Management (DCIM) and IP Address Management (IPAM) source of truth for racks, cables, and servers. |
| **[snipe/snipe-it](https://github.com/snipe/snipe-it)** | [![Stars](https://img.shields.io/github/stars/snipe/snipe-it?style=social&color=white)](https://github.com/snipe/snipe-it/stargazers) | 📦 Hardware Asset Management | Open-source IT asset management system for tracking physical servers, racks, warranties, and data-center hardware lifecycles. |
| **[netbootxyz/netboot.xyz](https://github.com/netbootxyz/netboot.xyz)** | [![Stars](https://img.shields.io/github/stars/netbootxyz/netboot.xyz?style=social&color=white)](https://github.com/netbootxyz/netboot.xyz/stargazers) | 🚀 PXE / iPXE Booting | Network-based OS installer and rescue environment built on iPXE for booting Linux distros and utilities directly over the network. |
| **[siderolabs/talos](https://github.com/siderolabs/talos)** | [![Stars](https://img.shields.io/github/stars/siderolabs/talos?style=social&color=white)](https://github.com/siderolabs/talos/stargazers) | ☸️ Immutable Kubernetes OS | Modern, API-driven, immutable Linux OS engineered specifically for running Kubernetes securely on bare metal without SSH or a shell. |
| **[metallb/metallb](https://github.com/metallb/metallb)** | [![Stars](https://img.shields.io/github/stars/metallb/metallb?style=social&color=white)](https://github.com/metallb/metallb/stargazers) | ⚖️ Bare-Metal Load Balancer | Standard network load-balancer implementation for bare-metal Kubernetes clusters using BGP and Layer 2 ARP/NDP protocols. |
| **[kubevirt/kubevirt](https://github.com/kubevirt/kubevirt)** | [![Stars](https://img.shields.io/github/stars/kubevirt/kubevirt?style=social&color=white)](https://github.com/kubevirt/kubevirt/stargazers) | 🖥️ K8s Virtualization | Virtualization add-on for Kubernetes enabling teams to run traditional VMs alongside containers directly on bare-metal K8s nodes. |
| **[harvester/harvester](https://github.com/harvester/harvester)** | [![Stars](https://img.shields.io/github/stars/harvester/harvester?style=social&color=white)](https://github.com/harvester/harvester/stargazers) | 🏗️ Hyperconverged Infrastructure | Open-source HCI solution built on Kubernetes, KubeVirt, and Longhorn for managing VMs and containers on bare-metal server clusters. |
| **[kubernetes-sigs/cluster-api](https://github.com/kubernetes-sigs/cluster-api)** | [![Stars](https://img.shields.io/github/stars/kubernetes-sigs/cluster-api?style=social&color=white)](https://github.com/kubernetes-sigs/cluster-api/stargazers) | 🔄 Declarative Cluster Lifecycle | Kubernetes sub-project providing declarative APIs to provision, upgrade, and operate multiple Kubernetes clusters on bare metal and cloud. |
| **[theforeman/foreman](https://github.com/theforeman/foreman)** | [![Stars](https://img.shields.io/github/stars/theforeman/foreman?style=social&color=white)](https://github.com/theforeman/foreman/stargazers) | ⚙️ Server Lifecycle Management | Complete lifecycle management tool for physical and virtual servers, integrating PXE/DHCP/DNS provisioning with Puppet/Ansible/Salt. |
| **[cobbler/cobbler](https://github.com/cobbler/cobbler)** | [![Stars](https://img.shields.io/github/stars/cobbler/cobbler?style=social&color=white)](https://github.com/cobbler/cobbler/stargazers) | 👢 Linux Provisioning Server | Classic Linux installation server that automates network-based OS provisioning via PXE, DHCP, DNS, and Kickstart/Preseed. |
| **[ipxe/ipxe](https://github.com/ipxe/ipxe)** | [![Stars](https://img.shields.io/github/stars/ipxe/ipxe?style=social&color=white)](https://github.com/ipxe/ipxe/stargazers) | 🔌 Network Boot Firmware | Leading open-source network boot firmware supporting HTTP, iSCSI, FCoE, and wireless booting beyond legacy PXE. |
| **[poseidon/matchbox](https://github.com/poseidon/matchbox)** | [![Stars](https://img.shields.io/github/stars/poseidon/matchbox?style=social&color=white)](https://github.com/poseidon/matchbox/stargazers) | 🔥 Immutable OS Provisioner | Lightweight network boot and provisioning service that matches bare-metal machines to profiles for Fedora CoreOS, Flatcar, and Talos. |
| **[metal3-io/baremetal-operator](https://github.com/metal3-io/baremetal-operator)** | [![Stars](https://img.shields.io/github/stars/metal3-io/baremetal-operator?style=social&color=white)](https://github.com/metal3-io/baremetal-operator/stargazers) | 🤖 K8s Bare Metal Operator | Kubernetes-native operator (powered by Ironic) for managing physical bare-metal hosts via declarative `BareMetalHost` CRDs. |
| **[oxidecomputer/omicron](https://github.com/oxidecomputer/omicron)** | [![Stars](https://img.shields.io/github/stars/oxidecomputer/omicron?style=social&color=white)](https://github.com/oxidecomputer/omicron/stargazers) | 🏢 Rack-Scale Cloud Control Plane | Open-source control plane powering Oxide's rack-scale, unified hardware/software on-premises cloud computer. |
| **[openstack/ironic](https://github.com/openstack/ironic)** | [![Stars](https://img.shields.io/github/stars/openstack/ironic?style=social&color=white)](https://github.com/openstack/ironic/stargazers) | 🛠️ Bare Metal Provisioning Engine | Battle-tested OpenStack project for provisioning and managing bare-metal hardware via IPMI, Redfish, and PXE/iPXE. |
| **[canonical/maas](https://github.com/canonical/maas)** | [![Stars](https://img.shields.io/github/stars/canonical/maas?style=social&color=white)](https://github.com/canonical/maas/stargazers) | ☁️ Metal as a Service | Canonical's bare-metal provisioning engine that turns physical data-center servers into an on-demand, cloud-like resource pool. |
| **[tinkerbell/tinkerbell](https://github.com/tinkerbell/tinkerbell)** | [![Stars](https://img.shields.io/github/stars/tinkerbell/tinkerbell?style=social&color=white)](https://github.com/tinkerbell/tinkerbell/stargazers) | 🔔 Cloud-Native Provisioning | CNCF sandbox bare-metal provisioning engine built for automated, workflow-driven OS imaging and hardware lifecycle management. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Bare-Metal-Cloud-Infrastructure&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Bare-Metal-Cloud-Infrastructure&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Bare Metal Cloud Infrastructure**! 🙏

If you found this curated directory helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing your favorite bare-metal tools or providers
- 📢 **Sharing** it with your infrastructure, DevOps, and platform engineering teams
- ☕ **Buying me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a pull request to add new bare-metal cloud providers, open-source provisioning tools, or hardware management standards.

---

## ⚖️ Disclaimer

Pricing, market capitalization, and GitHub Stars_Counts are point-in-time estimates and may change. Always verify current pricing and free-tier terms directly with each provider.
