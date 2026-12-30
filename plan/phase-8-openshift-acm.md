# Phase 8 — OpenShift: Advanced Cluster Management (Weeks 51–58)

**Why:** OpenShift is the enterprise Kubernetes distribution, and your target is **advanced cluster management** — running and governing a fleet of clusters, not a single one. This phase covers OpenShift day-2 operations at scale and Red Hat Advanced Cluster Management for Kubernetes (RHACM): hub/spoke lifecycle, policy governance, multicluster observability, GitOps delivery and disaster recovery.

**Deliverable:** `projects/openshift-fleet/` — an RHACM hub managing multiple clusters (OpenShift Local/SNO + a cloud cluster) with declarative provisioning, GitOps app delivery, fleet-wide policy governance, multicluster observability and a fleet operations runbook.

**Resources:** KodeKloud *OpenShift 4*; Red Hat *DO280* (OCP Admin II), *DO380* (OCP Admin III: Scaling Deployments), *DO432* (Multicluster Management with RHACM); OpenShift and RHACM documentation. Optional checkpoint: *EX432* (OpenShift Advanced Cluster Management).

## Courses Covered

### KodeKloud (1)
- [OpenShift 4](https://kodekloud.com/courses/openshift-4)

### Pluralsight (10)
- [OpenShift Fundamentals and Workload Deployment](https://www.pluralsight.com/courses/openshift-fundamentals-workload-deployment)
- [Securing an OpenShift Cluster](https://www.pluralsight.com/courses/openshift-cluster-securing)
- [Implementing Networking in OpenShift](https://www.pluralsight.com/courses/openshift-implementing-networking)
- [Configuring and Managing Kubernetes Storage and Scheduling](https://www.pluralsight.com/courses/configuring-managing-kubernetes-storage-scheduling)
- [Implementing GitOps for Kubernetes Applications](https://www.pluralsight.com/courses/implementing-gitops-kubernetes-apps)
- [Managing Apps on Kubernetes with Istio](https://www.pluralsight.com/courses/istio-managing-apps-kubernetes)
- [GitOps: The Big Picture](https://www.pluralsight.com/courses/gitops-the-big-picture)
- [Configuring and Managing Kubernetes Security](https://www.pluralsight.com/courses/configuring-managing-kubernetes-security-2)
- [Monitoring Key Systems with Prometheus Exporters](https://www.pluralsight.com/courses/monitoring-key-systems-prometheus-exporters)
- [Cloud Costs Management and Controls](https://www.pluralsight.com/courses/cloud-costs-management-controls)

> Course lists are derived from the linked week pages for this phase.

---

<!-- PROGRESS:START -->
## Progress

**OpenShift: Advanced Cluster Management** — **0 / 55** tasks complete (**0%**)

🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥

| Week / Module | Tasks | Progress |
| --- | --- | --- |
| Week 51 — OpenShift Foundations & Architecture | 0 / 7 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 52 — OpenShift Day-2 Operations & Upgrades | 0 / 7 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 53 — OpenShift for Developers, Networking & Storage | 0 / 7 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 54 — RHACM Foundations: Hub & Managed Clusters | 0 / 7 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 55 — Fleet Provisioning & Lifecycle at Scale | 0 / 6 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 56 — Governance & Policy at Scale | 0 / 7 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 57 — Multicluster Observability, App Lifecycle & DR | 0 / 7 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 58 — Advanced Fleet Operations, Scale & Capstone Exit | 0 / 7 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |

_Auto-generated from the linked week pages. Updated by [`scripts/update_progress.py`](../scripts/update_progress.py)._
<!-- PROGRESS:END -->

## Week Pages
- [Week 51 — OpenShift Foundations & Architecture](weeks/phase-8-week-51.md)
- [Week 52 — OpenShift Day-2 Operations & Upgrades](weeks/phase-8-week-52.md)
- [Week 53 — OpenShift for Developers, Networking & Storage](weeks/phase-8-week-53.md)
- [Week 54 — RHACM Foundations: Hub & Managed Clusters](weeks/phase-8-week-54.md)
- [Week 55 — Fleet Provisioning & Lifecycle at Scale](weeks/phase-8-week-55.md)
- [Week 56 — Governance & Policy at Scale](weeks/phase-8-week-56.md)
- [Week 57 — Multicluster Observability, App Lifecycle & DR](weeks/phase-8-week-57.md)
- [Week 58 — Advanced Fleet Operations, Scale & Capstone Exit](weeks/phase-8-week-58.md)

---

## Exit Criteria
- [ ] Run an RHACM hub managing 2+ clusters with declarative provisioning
- [ ] Fleet-wide governance policy enforced (inform + enforce) via GitOps
- [ ] Multicluster observability dashboard + app delivered to all clusters
- [ ] Backup/restore (OADP) + a DR drill demonstrated
- [ ] Fleet architecture + operations runbook committed in `projects/openshift-fleet/`

