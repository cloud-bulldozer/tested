# OpenShift Tested Maximums

> **⚠️ Disclaimer:** The Achieved Tested Maximum is not a guarantee or a hard limit, it is heavily dependent on many factors including infrastructure, workload type, and cluster configuration.

> **Automated Document:** This file is dynamically updated by Chaibot. It queries Prow and Performance and Scale's Orion-MCP to determine the highest scalability metrics achieved in recent successful test runs.

>  Each Metric should be considered unique, meaning if we achieved 500 nodes and 1000 pods, it shouldn't be assumed we tested 500 nodes with 1000 pods per node. 

## 🤖 Update Metadata

* **Last Updated:** `2026-11-30`
* **OpenShift Version:** `5.0`
* **Infrastructure Platform:** `AWS` (e.g., AWS, GCP, Bare Metal)
* **Prow Job Reference(s):** `[ [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) , [cudn-density-single-ns-1000-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-cudn-density-single-ns-1000-24nodes/2127251701973913600) , [daily-virt-6nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-metal-5.0-nightly-x86-daily-virt-6nodes/2105462990689013760) , [network-workloads](https://prow.ci.openshift.org/view/gs/test-platform-results/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-network-workloads/2127251705337745408) ] `

## 🌐 Cluster-Wide Maximums

These metrics represent the highest total limits tested across the entire OpenShift cluster. 

| Resource | Achieved Maximum | Notes & Observations | Prow Job |
| :--- | :--- | :--- | :--- |
| **Worker Nodes** | `252` | `AWS m5.xlarge workers, 3x m6a.4xlarge control plane, OCP 5.0.0-0.nightly-2026-08-30-014421` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **Pods (Cluster Total)** | `61,854` | `Achieved via node-density with 245 pods/node across 252 workers` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **Namespaces** | `2,343` | `Includes 2,268 workload namespaces from cluster-density-v2 plus system namespaces` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **CUDNs** | `1,000` | `L2 CUDNs in a single namespace, ENABLE_LAYER_3=false; workaround_deployed` | [cudn-density-single-ns-1000-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-cudn-density-single-ns-1000-24nodes/2127251701973913600) |

## 📦 Namespace-Scoped Maximums

These metrics represent the highest density achieved within a single namespace/project.

| Resource | Achieved Maximum | Notes & Observations | Prow Job | 
| :--- | :--- | :--- | :--- |
| **Pods per Namespace** | `1,000` | `From node-density-cni with 1000 iterationsPerNamespace, 200 pods/node` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) | 
| **ConfigMaps per Namespace** | `10` | `Created per namespace in cluster-density-v2 workload` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) | 
| **Secrets per Namespace** | `10` | `Created per namespace in cluster-density-v2 workload` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) | 
| **Services per Namespace** | `5` | `Created per namespace in cluster-density-v2 workload` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) | 

## 🕸️ Networking & Routing

Tested maximums for the cluster's software-defined network and ingress controllers.

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Routes** | `4,544` | `Created across 2,268 namespaces in cluster-density-v2 (2 routes/namespace)` |  [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **Services** | `11,437` | `Created across 2,268 namespaces in cluster-density-v2 (5 services/namespace)` |  [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **Network Polices** | `N/A` | `Orion data: netpolReadyLatency P99 avg=4.1s across 3 runs; count not individually reported` | [netpol-24nodes](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-netpol-24nodes) |
| **Endpoints per Service** | `N/A` | `Not independently tested` |  N/A |
| **L2 UDNs** | `63` | `From udn-density-pods step in control-plane-252nodes job` | [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **L3 UDNs** | `N/A` | `Not tested; udn-density used L2 topology` | N/A |
| **L2 BGP CUDNs** | `72` | `72 L2 BGP CUDNs with RouteAdvertisements from udn-bgp workload on AWS` | [network-workloads](https://prow.ci.openshift.org/view/gs/test-platform-results/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-network-workloads/2127251705337745408) |

## 🖥️ OpenShift Virtualization (CNV)

Tested maximums specific to virtual machine workloads running via OpenShift Virtualization.

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Virtual Machines (Cluster Total)** | `100` | `100 Fedora VMs on Bare Metal (4 workers), CNV 5.0.0, L2 UDN with l2bridge binding` | [daily-virt-6nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-metal-5.0-nightly-x86-daily-virt-6nodes/2105462990689013760) | 
| **Virtual Machines per Node** | `25` | `100 VMs / 4 worker nodes; target was 50/node but limited by iteration count` |  [daily-virt-6nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-metal-5.0-nightly-x86-daily-virt-6nodes/2105462990689013760) |
| **Max VM Density (vCPU / Core)** | `1 vCPU / 1Gi` | `Each VM configured with 1 vCPU and 1Gi memory` |  [daily-virt-6nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-metal-5.0-nightly-x86-daily-virt-6nodes/2105462990689013760) |
| **Concurrent VM Migrations** | `N/A` | `Not tested in this run` |  N/A |

## ⚙️ Additional Kubernetes Resources

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Deployments** | `11,411` | `Created across 2,268 namespaces in cluster-density-v2 (5 deployments/namespace)` |  [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **Custom Resource Definitions (CRDs)** | `1,024` | `Created via crd-scale workload in 51 seconds` |  [control-plane-252nodes](https://prow.ci.openshift.org/view/gs/origin-ci-test/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-252nodes/2094357209625399296) |
| **Persistent Volume Claims (PVCs)** | `N/A` | `Not independently tested` |  N/A |
| **RoleBindings** | `N/A` | `Not independently tested` |  N/A |
