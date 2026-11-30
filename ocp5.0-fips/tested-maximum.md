# OpenShift Tested Maximums

> **⚠️ Disclaimer:** The Achieved Tested Maximum is not a guarantee or a hard limit, it is heavily dependent on many factors including infrastructure, workload type, and cluster configuration.

> **Automated Document:** This file is dynamically updated by Chaibot. It queries Prow and Performance and Scale's Orion-MCP to determine the highest scalability metrics achieved in recent successful test runs.

>  Each Metric should be considered unique, meaning if we achieved 500 nodes and 1000 pods, it shouldn't be assumed we tested 500 nodes with 1000 pods per node. 

## 🤖 Update Metadata

* **Last Updated:** `2026-11-30`
* **OpenShift Version:** `5.0`
* **Infrastructure Platform:** `AWS (FIPS)`
* **FIPS Mode:** `Enabled`
* **Prow Job Reference(s):** `[ [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) , [control-plane-fips-6nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-6nodes/2104953712265924608) ] `

## 🌐 Cluster-Wide Maximums

These metrics represent the highest total limits tested across the entire OpenShift cluster. 

| Resource | Achieved Maximum | Notes & Observations | Prow Job |
| :--- | :--- | :--- | :--- |
| **Worker Nodes** | `24` | `AWS m6i.xlarge workers, 3x m6i.xlarge control plane, 3x r5.xlarge infra, OCP 5.0.0-0.nightly-2026-09-28-094035, FIPS enabled` | [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) |
| **Pods (Cluster Total)** | `5,524` | `Achieved via node-density with 245 pods/node across 24 workers (5,456 Running at peak)` | [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) |
| **Namespaces** | `290` | `Includes 216 workload namespaces from cluster-density-v2 plus system namespaces` | [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) |
| **CUDNs** | `N/A` | `Not tested in FIPS mode; workaround_deployed` | N/A |

## 📦 Namespace-Scoped Maximums

These metrics represent the highest density achieved within a single namespace/project.

| Resource | Achieved Maximum | Notes & Observations | Prow Job | 
| :--- | :--- | :--- | :--- |
| **Pods per Namespace** | `1,000` | `From node-density-cni with 1000 iterationsPerNamespace, 200 pods/node` | [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) | 
| **ConfigMaps per Namespace** | `10` | `Created per namespace in cluster-density-v2 workload` | [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) | 
| **Secrets per Namespace** | `10` | `Created per namespace in cluster-density-v2 workload` | [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) | 
| **Services per Namespace** | `5` | `Created per namespace in cluster-density-v2 workload` | [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) | 

## 🕸️ Networking & Routing

Tested maximums for the cluster's software-defined network and ingress controllers.

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Routes** | `432` | `Created across 216 namespaces in cluster-density-v2 (2 routes/namespace)` |  [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) |
| **Services** | `1,080` | `Created across 216 namespaces in cluster-density-v2 (5 services/namespace)` |  [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) |
| **Network Polices** | `N/A` | `Not tested in FIPS mode` | N/A |
| **Endpoints per Service** | `N/A` | `Not independently tested` |  N/A |
| **L2 UDNs** | `N/A` | `Not tested in FIPS mode; no udn-density step in FIPS job` | N/A |
| **L3 UDNs** | `N/A` | `Not tested in FIPS mode` | N/A |
| **L2 BGP CUDNs** | `N/A` | `Not tested in FIPS mode` | N/A |

## 🖥️ OpenShift Virtualization (CNV)

Tested maximums specific to virtual machine workloads running via OpenShift Virtualization.

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Virtual Machines (Cluster Total)** | `N/A` | `Not tested in FIPS mode` | N/A | 
| **Virtual Machines per Node** | `N/A` | `Not tested in FIPS mode` |  N/A |
| **Max VM Density (vCPU / Core)** | `N/A` | `Not tested in FIPS mode` |  N/A |
| **Concurrent VM Migrations** | `N/A` | `Not tested in FIPS mode` |  N/A |

## ⚙️ Additional Kubernetes Resources

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Deployments** | `1,080` | `Created across 216 namespaces in cluster-density-v2 (5 deployments/namespace)` |  [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) |
| **Custom Resource Definitions (CRDs)** | `1,024` | `Created via crd-scale workload in 51 seconds` |  [control-plane-fips-24nodes](https://prow.ci.openshift.org/view/gs/test-platform-results-public/logs/periodic-ci-openshift-eng-ocp-perfscale-main-aws-5.0-nightly-x86-control-plane-fips-24nodes/2104863113965735936) |
| **Persistent Volume Claims (PVCs)** | `N/A` | `Not tested in FIPS mode` |  N/A |
| **RoleBindings** | `N/A` | `Not tested in FIPS mode` |  N/A |
