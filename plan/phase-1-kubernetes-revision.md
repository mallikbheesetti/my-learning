# Phase 1 — Kubernetes Revision & Re-Fluency (Weeks 1–5)

**Why:** CKA held, but hands-on Kubernetes was ~2 years ago. Rebuild muscle memory
before going deep. Treat this as a *refresh*, not first-time learning.

**Deliverable:** An automated, re-runnable cluster bootstrap (kind/k3d) + runbook in `projects/k8s-bootstrap/`.

**Resources:** KodeKloud *Kubernetes for the Absolute Beginners*, CKA course labs,
`kubectl` docs, Killer Coda / killercoda playgrounds.

## Courses Covered

### KodeKloud (4)
- [Kubernetes for the Absolute Beginners – Hands-on Tutorial](https://kodekloud.com/courses/kubernetes-for-the-absolute-beginners-hands-on-tutorial)
- [Certified Kubernetes Administrator (CKA)](https://kodekloud.com/courses/certified-kubernetes-administrator-cka)
- [Kubernetes Networking Deep Dive (CNI, Services, Ingress)](https://kodekloud.com/courses/kubernetes-networking)
- [Kubernetes Troubleshooting for Application Developers](https://kodekloud.com/courses/kubernetes-troubleshooting-for-application-developers)

### Pluralsight (15)
- [Packaging Applications with Helm for Kubernetes](https://www.pluralsight.com/courses/kubernetes-packaging-applications-helm)
- [Kubernetes Installation and Configuration Fundamentals](https://www.pluralsight.com/courses/kubernetes-installation-configuration-fundamentals)
- [CKA: Network Policies and Traffic Management](https://www.pluralsight.com/courses/cka-kubernetes-network-policies-traffic-management)
- [Welcome to Kubectl for Kubernetes](https://www.pluralsight.com/courses/kubernetes-welcome-to-kubectl)
- [Getting Started with Kubernetes](https://www.pluralsight.com/courses/kubernetes-getting-started-2023)
- [Managing Kubernetes Controllers and Deployments](https://www.pluralsight.com/courses/managing-kubernetes-controllers-deployments)
- [Deploying Stateful Applications in Kubernetes](https://www.pluralsight.com/courses/kubernetes-deploying-stateful-applications)
- [Configuring and Managing Kubernetes Storage and Scheduling](https://www.pluralsight.com/courses/configuring-managing-kubernetes-storage-scheduling)
- [Managing Ingress Traffic Patterns for Kubernetes Services](https://www.pluralsight.com/courses/managing-ingress-traffic-patterns-kubernetes-services)
- [Configuring and Managing Kubernetes Security](https://www.pluralsight.com/courses/configuring-managing-kubernetes-security-2)
- [Configuring and Managing Kubernetes Networking, Services, and Ingress](https://www.pluralsight.com/courses/configuring-managing-kubernetes-networking-services-ingress)
- [Hands-On Kubernetes Troubleshooting](https://www.pluralsight.com/courses/hands-on-kubernetes-troubleshooting)
- [CKA: Securing Access with RBAC and Admission Controls](https://www.pluralsight.com/courses/cka-securing-access-with-rbac-and-admission-controls)
- [CKA: Managing Cluster Lifecycle and Upgrades](https://www.pluralsight.com/courses/cka-kubernetes-managing-cluster-lifecycle-upgrades)
- [CKA: Kubernetes Foundations](https://www.pluralsight.com/courses/cka-kubernetes-foundations)

> Course lists are derived from the linked week pages for this phase.

---

<!-- PROGRESS:START -->
## Progress

**Kubernetes Revision & Re-Fluency** — **30 / 30** tasks complete (**100%**)

🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩

| Week / Module | Tasks | Progress |
| --- | --- | --- |
| Week 1 — Environment + Fundamentals Refresh | 6 / 6 | 🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩 100% |
| Week 2 — Workloads & Controllers | 6 / 6 | 🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩 100% |
| Week 3 — Networking, Services & Config | 6 / 6 | 🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩 100% |
| Week 4 — Scheduling, Storage & Troubleshooting | 6 / 6 | 🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩 100% |
| Week 5 — Internals, Backup & Cold Mock CKA | 6 / 6 | 🟩🟩🟩🟩🟩🟩🟩🟩🟩🟩 100% |

_Auto-generated from the linked week pages. Updated by [`scripts/update_progress.py`](../scripts/update_progress.py)._
<!-- PROGRESS:END -->

## Week Pages
- [Week 1 — Environment + Fundamentals Refresh](weeks/phase-1-week-01.md)
- [Week 2 — Workloads & Controllers](weeks/phase-1-week-02.md)
- [Week 3 — Networking, Services & Config](weeks/phase-1-week-03.md)
- [Week 4 — Scheduling, Storage & Troubleshooting](weeks/phase-1-week-04.md)
- [Week 5 — Internals, Backup & Cold Mock CKA](weeks/phase-1-week-05.md)

> Each week page lists its topics with primary **KodeKloud** course links (YouTube search as fallback) plus that week's deliverable and exit check.

---

## Exit Criteria (do not advance until met)
- [x] Can bootstrap a cluster and deploy a full app (Deployment+Service+Ingress+Config) from memory in <30 min
- [x] Timed CKA-style mock completed cold with pass-equivalent score
- [x] Bootstrap project committed and re-runnable from scratch
