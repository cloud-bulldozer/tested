# OpenShift Tested Maximums

> **⚠️ Disclaimer:** The Achieved Tested Maximum is not a guarantee or a hard limit, it is heavily dependent on many factors including infrastructure, workload type, and cluster configuration.

> **Automated Document:** This file is dynamically updated by Chaibot. It queries Prow and Performance and Scale's Orion-MCP to determine the highest scalability metrics achieved in recent successful test runs.

>  Each Metric should be considered unique, meaning if we achieved 500 nodes and 1000 pods, it shouldn't be assumed we tested 500 nodes with 1000 pods per node. 

## 🤖 Update Metadata

* **Last Updated:** `{{LAST_UPDATED_TIMESTAMP}}`
* **OpenShift Version:** `{{OCP_VERSION}}`
* **Infrastructure Platform:** `{{INFRA_PLATFORM}}` (e.g., AWS, GCP, Bare Metal)
* **Prow Job Reference(s):** `[ {{PROW_JOB_URL}} , <could be many>] `

## 🌐 Cluster-Wide Maximums

These metrics represent the highest total limits tested across the entire OpenShift cluster. 

| Resource | Achieved Maximum | Notes & Observations | Prow Job |
| :--- | :--- | :--- | :--- |
| **Worker Nodes** | `{{MAX_NODES_ACHIEVED}}` | `{{NOTES_NODES}}` | `{{PROW_JOB_URL}}` |
| **Pods (Cluster Total)** | `{{MAX_PODS_CLUSTER_ACHIEVED}}` | `{{NOTES_CLUSTER_PODS}}` | `{{PROW_JOB_URL}}` |
| **Namespaces** | `{{MAX_NAMESPACES_ACHIEVED}}` | `{{NOTES_NAMESPACES}}` | `{{PROW_JOB_URL}}` |
| **CUDNs** | `{{MAX_NAMESPACES_ACHIEVED}}` | `{{CAVEATS{workaround_deployed}}}` | `{{PROW_JOB_URL}}` |

## 📦 Namespace-Scoped Maximums

These metrics represent the highest density achieved within a single namespace/project.

| Resource | Achieved Maximum | Notes & Observations | Prow Job | 
| :--- | :--- | :--- | :--- |
| **Pods per Namespace** | `{{MAX_PODS_PER_NS}}` | `{{NOTES_PODS_NS}}` | `{{PROW_JOB_URL}}` |
| **ConfigMaps per Namespace** | `{{MAX_CM_PER_NS}}` | `{{NOTES_CM_NS}}` | `{{PROW_JOB_URL}}` | 
| **Secrets per Namespace** | `{{MAX_SECRETS_PER_NS}}` | `{{NOTES_SECRETS_NS}}` | `{{PROW_JOB_URL}}` | 
| **Services per Namespace** | `{{MAX_SVC_PER_NS}}` | `{{NOTES_SVC_NS}}` | `{{PROW_JOB_URL}}` | 

## 🕸️ Networking & Routing

Tested maximums for the cluster's software-defined network and ingress controllers.

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Routes** | `{{MAX_ROUTES}}` | `{{NOTES_ROUTES}}` |  `{{PROW_JOB_URL}}` |
| **Services** | `{{MAX_SERVICES}}` | `{{NOTES_SERVICES}}` |  `{{PROW_JOB_URL}}` |
| **Network Polices** | `{{MAX_NETPOL}}` | `{{NOTES_NETPOL}}` | `{{PROW_JOB_URL}}` |
| **Endpoints per Service** | `{{MAX_ENDPOINTS_PER_SVC}}` | `{{NOTES_ENDPOINTS}}` |  `{{PROW_JOB_URL}}` |
| **L2 UDNs** | `{{MAX_L2_UDNS}}` | `{{NOTES_L2_UDNS}}` | `{{PROW_JOB_URL}}` |
| **L3 UDNs** | `{{MAX_L3_UDNS}}` | `{{NOTES_L3_UDNS}}` | `{{PROW_JOB_URL}}` |
| **L2 BGP CUDNs** | `{{MAX_L2_BGP_UDNS}}` | `{{NOTES_L2_BGP_UDNS}}` | `{{PROW_JOB_URL}}` |

## 🖥️ OpenShift Virtualization (CNV)

Tested maximums specific to virtual machine workloads running via OpenShift Virtualization.

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Virtual Machines (Cluster Total)** | `{{MAX_VMS_CLUSTER_ACHIEVED}}` | `{{NOTES_VMS_CLUSTER}}` | `{{PROW_JOB_URL}}` | 
| **Virtual Machines per Node** | `{{MAX_VMS_PER_NODE}}` | `{{NOTES_VMS_NODE}}` |  `{{PROW_JOB_URL}}` |
| **Max VM Density (vCPU / Core)** | `{{MAX_VM_VCPU_DENSITY}}` | `{{NOTES_VM_DENSITY}}` |  `{{PROW_JOB_URL}}` |
| **Concurrent VM Migrations** | `{{MAX_CONCURRENT_VM_MIGRATIONS}}` | `{{NOTES_VM_MIGRATIONS}}` |  `{{PROW_JOB_URL}}` |

## ⚙️ Additional Kubernetes Resources

| Resource | Achieved Maximum | Notes & Observations |  Prow Job |
| :--- | :--- | :--- |  :--- |
| **Deployments** | `{{MAX_DEPLOYMENTS}}` | `{{NOTES_DEPLOYMENTS}}` |  `{{PROW_JOB_URL}}` |
| **Custom Resource Definitions (CRDs)** | `{{MAX_CRDS}}` | `{{NOTES_CRDS}}` |  `{{PROW_JOB_URL}}` |
| **Persistent Volume Claims (PVCs)** | `{{MAX_PVCS}}` | `{{NOTES_PVCS}}` |  `{{PROW_JOB_URL}}` |
| **RoleBindings** | `{{MAX_ROLEBINDINGS}}` | `{{NOTES_ROLEBINDINGS}}` |  `{{PROW_JOB_URL}}` |
