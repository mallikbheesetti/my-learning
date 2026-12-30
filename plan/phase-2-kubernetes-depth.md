# Phase 2 — Kubernetes Depth & Application Delivery (Weeks 6–14)

**Why:** Move from "can run workloads" to "can design, package and deliver
production applications on Kubernetes."

**Deliverable:** `projects/helm-umbrella-app/` — an API + worker + DB app deployed
via a Helm umbrella chart with Kustomize overlays for dev/staging/prod, plus
service mesh labs for Istio, Consul and Cilium Service Mesh.

**Resources:** KodeKloud *Kubernetes Networking Deep Dive*, *Cilium Certified Associate (CCA)*,
*Istio Service Mesh*, *Istio Certified Associate (ICA)*, *HashiCorp Certified: Consul Associate*,
*Helm for Beginners*, *Kustomize*, *Kubernetes Operators*, *Kubernetes Autoscaling*,
*Kubernetes Troubleshooting for Application Developers*.

## Courses Covered

### KodeKloud (11)
- [Kubernetes Networking Deep Dive (CNI, Services, Ingress)](https://kodekloud.com/courses/kubernetes-networking)
- [Cilium Certified Associate (CCA)](https://kodekloud.com/courses/cilium-certified-associate-cca)
- [Kubernetes Troubleshooting for Application Developers](https://kodekloud.com/courses/kubernetes-troubleshooting-for-application-developers)
- [OpenShift 4](https://kodekloud.com/courses/openshift-4)
- [Istio Certified Associate (ICA)](https://kodekloud.com/courses/istio-certified-associate)
- [Istio Service Mesh](https://kodekloud.com/courses/istio-service-mesh)
- [HashiCorp Certified: Consul Associate](https://kodekloud.com/courses/hashicorp-certified-consul-associate-certification)
- [Helm for Beginners](https://kodekloud.com/courses/helm-for-beginners)
- [Kustomize](https://kodekloud.com/courses/kustomize)
- [Kubernetes Operators](https://kodekloud.com/courses/kubernetes-operators)
- [Kubernetes Autoscaling (HPA/VPA/CPA/KEDA)](https://kodekloud.com/courses/kubernetes-autoscaling)

### Pluralsight (15)
- [CKA: Network Policies and Traffic Management](https://www.pluralsight.com/courses/cka-kubernetes-network-policies-traffic-management)
- [Managing Ingress Traffic Patterns for Kubernetes Services](https://www.pluralsight.com/courses/managing-ingress-traffic-patterns-kubernetes-services)
- [Configuring and Managing Kubernetes Networking, Services, and Ingress](https://www.pluralsight.com/courses/configuring-managing-kubernetes-networking-services-ingress)
- [Monitoring Key Systems with Prometheus Exporters](https://www.pluralsight.com/courses/monitoring-key-systems-prometheus-exporters)
- [Hands-On Kubernetes Troubleshooting](https://www.pluralsight.com/courses/hands-on-kubernetes-troubleshooting)
- [Implementing Networking in OpenShift](https://www.pluralsight.com/courses/openshift-implementing-networking)
- [Packaging Applications with Helm for Kubernetes](https://www.pluralsight.com/courses/kubernetes-packaging-applications-helm)
- [OpenShift Fundamentals and Workload Deployment](https://www.pluralsight.com/courses/openshift-fundamentals-workload-deployment)
- [Supply Chain Security for CKS](https://www.pluralsight.com/courses/supply-chain-security-cks-cert)
- [Getting Started with Kustomize](https://www.pluralsight.com/courses/kustomize-getting-started)
- [Configuring and Managing Kubernetes Security](https://www.pluralsight.com/courses/configuring-managing-kubernetes-security-2)
- [Developing Kubernetes Operators from the Ground Up](https://www.pluralsight.com/courses/developing-kubernetes-operators-from-the-ground-up)
- [Getting Started with Kubernetes](https://www.pluralsight.com/courses/kubernetes-getting-started-2023)
- [Horizontal Pod Autoscaling in Kubernetes](https://www.pluralsight.com/courses/kubernetes-horizontal-pod-autoscaling)
- [Managing Kubernetes Controllers and Deployments](https://www.pluralsight.com/courses/managing-kubernetes-controllers-deployments)

> Course lists are derived from the linked week pages for this phase.

---

<!-- PROGRESS:START -->
## Progress

**Kubernetes Depth & Application Delivery** — **0 / 55** tasks complete (**0%**)

🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥

| Week / Module | Tasks | Progress |
| --- | --- | --- |
| Week 6 — Networking Deep Dive I + Cilium eBPF | 0 / 8 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 7 — Networking Deep Dive II + Service Mesh | 0 / 14 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 8 — Helm I | 0 / 6 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 9 — Helm II | 0 / 5 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 10 — Kustomize | 0 / 5 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 11 — Kubernetes Operators I | 0 / 5 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 12 — Kubernetes Operators II | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 13 — Autoscaling & Troubleshooting | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 14 — Project Integration & Exit | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |

_Auto-generated from the linked week pages. Updated by [`scripts/update_progress.py`](../scripts/update_progress.py)._
<!-- PROGRESS:END -->

## Week Pages
- [Week 6 — Networking Deep Dive I + Cilium eBPF](weeks/phase-2-week-06.md)
- [Week 7 — Networking Deep Dive II + Service Mesh](weeks/phase-2-week-07.md)
- [Week 8 — Helm I](weeks/phase-2-week-08.md)
- [Week 9 — Helm II](weeks/phase-2-week-09.md)
- [Week 10 — Kustomize](weeks/phase-2-week-10.md)
- [Week 11 — Kubernetes Operators I](weeks/phase-2-week-11.md)
- [Week 12 — Kubernetes Operators II](weeks/phase-2-week-12.md)
- [Week 13 — Autoscaling & Troubleshooting](weeks/phase-2-week-13.md)
- [Week 14 — Project Integration & Exit](weeks/phase-2-week-14.md)

---

## Exit Criteria
- [ ] Can package and ship a multi-service app with Helm + Kustomize
- [ ] Can explain Service/Ingress/DNS packet flows and CNI choices (including Cilium eBPF)
- [ ] Enabled mTLS and traffic shifting on the umbrella app with Istio; compared Consul and Cilium Service Mesh
- [ ] Built and deployed a minimal operator
- [ ] Umbrella chart deploys cleanly across three overlays
