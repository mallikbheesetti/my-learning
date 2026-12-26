# Phase 4 · Week 31 — Ansible Revision II + AAP/Tower Operations

[← Back to Phase 4](../phase-4-iac.md) | [Weeks index](00-index.md) | [Overview](../00-overview.md)

**Goal:** Roles, collections, testing, and day-2 Ansible Automation Platform (AAP) / Tower operations.

## Topics
- [ ] Roles, collections, galaxy; dynamic inventory (AWS) — [Pluralsight · Ansible Collections, Reusability, and Best Practices](https://www.pluralsight.com/courses/ansible-collections-reusability-best-practices) — [Pluralsight Lab · Hardening Role with Ansible](https://www.pluralsight.com/labs/aws/creating-a-mandatory-system-hardening-role-using-ansible) — [KodeKloud · Ansible Basics](https://kodekloud.com/courses/ansible-for-the-absolute-beginners-course) — [Video](https://www.youtube.com/watch?v=CfWwNk-_ssE) — [Video 2](https://www.youtube.com/watch?v=hWlc3IgnBUA) — [Docs](https://galaxy.ansible.com/)
- [ ] Molecule for role testing; CI for Ansible (ansible-lint, yamllint) — [Pluralsight · Getting Started with Ansible](https://www.pluralsight.com/courses/getting-started-ansible) — [Pluralsight Lab · Getting Started with Ansible](https://www.pluralsight.com/labs/aws/getting-started-with-ansible) — [Video](https://www.youtube.com/watch?v=hglpWHMyFHA) — [Docs](https://ansible.readthedocs.io/projects/molecule/)
- [ ] Ansible for K8s (kubernetes.core collection) — [Pluralsight · Getting Started with Ansible](https://www.pluralsight.com/courses/getting-started-ansible) — [Pluralsight Lab · Getting Started with Ansible](https://www.pluralsight.com/labs/aws/getting-started-with-ansible) — [Video](https://www.youtube.com/watch?v=NkeVN-E1DO4) — [Docs](https://docs.ansible.com/ansible/latest/collections/kubernetes/core/index.html)
- [ ] AAP/Tower objects and workflow: projects (Git SCM), inventories, credentials, job templates, workflows, surveys, RBAC — [Docs](https://docs.ansible.com/automation-controller/latest/html/userguide/index.html) — [Video](https://www.youtube.com/watch?v=V7s3zKX8mJg)
- [ ] AAP/Tower maintenance and operations: backups/restore, upgrades, health checks, logs, execution environment management — [Docs](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/latest/html/automation_controller_administration_guide/index) — [Docs 2](https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/latest/html/automation_controller_user_guide/controller-jobs)
- [ ] Git-driven Ansible usage in AAP/Tower: webhook/SCM sync, PR-based promotion, credentialed runs, approvals — [Docs](https://docs.ansible.com/automation-controller/latest/html/userguide/projects.html#manage-playbooks-using-source-control) — [Video](https://www.youtube.com/watch?v=2L1Q7fZ9Z2w)

## Deliverable
- role + Molecule test passing + AAP/Tower job template/workflow running from Git

## Exit check
- [ ] Molecule test green for a role — [Docs](https://ansible.readthedocs.io/projects/molecule/)
- [ ] Can create and run a Git-backed AAP/Tower job template/workflow with RBAC and credentials

> Mark topics `[x]` as you finish them and commit this page to track progress.
