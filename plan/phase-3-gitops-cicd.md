# Phase 3 — GitOps & CI/CD Depth (Weeks 15–22)

**Why:** Spinnaker/Jenkins are only basic. GitOps (ArgoCD) is the modern default
and central to platform work. Strengthen pipelines and delivery strategy.

**Deliverable:** `projects/gitops-platform/` — Git repo driving ArgoCD to sync
apps to the cluster (app-of-apps), with a CI pipeline that builds an image.

**Resources:** KodeKloud *ArgoCD/GitOps* content, *Jenkins for Beginners*,
CI/CD learning path, GitHub Actions docs, Argo Rollouts docs,
Spinnaker docs (deepen only if used at work).

## Courses Covered

### KodeKloud (3)
- [GIT for Beginners](https://kodekloud.com/courses/git-for-beginners)
- [GitHub Administration Certification](https://kodekloud.com/courses/github-administration-certification)
- [Jenkins for Beginners](https://kodekloud.com/courses/jenkins-for-beginners)

### Pluralsight (11)
- [Advanced Git](https://www.pluralsight.com/courses/advanced-git)
- [Authoring and Maintaining GitHub Actions Workflows](https://www.pluralsight.com/courses/github-actions-authoring-maintaining-workflows)
- [CKA: Securing Access with RBAC and Admission Controls](https://www.pluralsight.com/courses/cka-securing-access-with-rbac-and-admission-controls)
- [OpenShift Fundamentals and Workload Deployment](https://www.pluralsight.com/courses/openshift-fundamentals-workload-deployment)
- [GitOps: The Big Picture](https://www.pluralsight.com/courses/gitops-the-big-picture)
- [Getting Started with Argo CD](https://www.pluralsight.com/courses/argo-cd-getting-started)
- [Implementing GitOps for Kubernetes Applications](https://www.pluralsight.com/courses/implementing-gitops-kubernetes-apps)
- [Using GitOps to Automate Kubernetes Deployments with Flux 2](https://www.pluralsight.com/courses/gitops-kubernetes-flux-2-automate-deployments-using)
- [Securing an OpenShift Cluster](https://www.pluralsight.com/courses/openshift-cluster-securing)
- [Jenkins Pipelines](https://www.pluralsight.com/courses/jenkins-pipelines)
- [Automating Kubernetes Deployments Using a GitOps Workflow](https://www.pluralsight.com/courses/automating-kubernetes-deployments-gitops-workflow)

> Course lists are derived from the linked week pages for this phase.

---

<!-- PROGRESS:START -->
## Progress

**GitOps & CI/CD Depth** — **0 / 36** tasks complete (**0%**)

🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥

| Week / Module | Tasks | Progress |
| --- | --- | --- |
| Week 15 — Git & Branching Discipline | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 16 — GitHub Actions (Modern CI) | 0 / 6 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 17 — ArgoCD I | 0 / 5 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 18 — ArgoCD II | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 19 — Jenkins (Deepen from Basic) | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 20 — Spinnaker (Deepen from Basic) | 0 / 5 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 21 — Progressive Delivery | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |
| Week 22 — Project Integration & Exit | 0 / 4 | 🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥 0% |

_Auto-generated from the linked week pages. Updated by [`scripts/update_progress.py`](../scripts/update_progress.py)._
<!-- PROGRESS:END -->

## Week Pages
- [Week 15 — Git & Branching Discipline](weeks/phase-3-week-15.md)
- [Week 16 — GitHub Actions (Modern CI)](weeks/phase-3-week-16.md)
- [Week 17 — ArgoCD I](weeks/phase-3-week-17.md)
- [Week 18 — ArgoCD II](weeks/phase-3-week-18.md)
- [Week 19 — Jenkins (Deepen from Basic)](weeks/phase-3-week-19.md)
- [Week 20 — Spinnaker (Deepen from Basic)](weeks/phase-3-week-20.md)
- [Week 21 — Progressive Delivery](weeks/phase-3-week-21.md)
- [Week 22 — Project Integration & Exit](weeks/phase-3-week-22.md)

---

## Exit Criteria
- [ ] A pushed commit flows through CI → image → GitOps sync → running cluster
- [ ] Canary/blue-green rollout with automated rollback demonstrated
- [ ] Can explain ArgoCD vs Jenkins vs Spinnaker trade-offs
