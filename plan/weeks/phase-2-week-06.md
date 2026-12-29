# Phase 2 · Week 6 — Networking Deep Dive I + Cilium eBPF

[← Back to Phase 2](../phase-2-kubernetes-depth.md) | [Weeks index](00-index.md) | [Overview](../00-overview.md)

**Goal:** Go under the hood of CNI, kube-proxy, DNS and Cilium's eBPF datapath.

## Topics
- [ ] CNI fundamentals: plugin model, pod IP allocation, VXLAN vs host-gw — [Pluralsight · CKA: Network Policies and Traffic Management](https://www.pluralsight.com/courses/cka-kubernetes-network-policies-traffic-management) — [Pluralsight Lab · Configure Networking, Services and Ingress](https://www.pluralsight.com/labs/aws/configure-kubernetes-networking-services-and-ingress) — [KodeKloud · Kubernetes Networking Deep Dive](https://kodekloud.com/courses/kubernetes-networking) — [Video](https://www.youtube.com/watch?v=l2BS_kuQxBA) — [Video 2](https://www.youtube.com/watch?v=J8jAzqbXxjE) — [Docs](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [ ] Deploy a CNI (Calico or Cilium) on your kind cluster — [Pluralsight · CKA: Network Policies and Traffic Management](https://www.pluralsight.com/courses/cka-kubernetes-network-policies-traffic-management) — [Pluralsight Lab · Configure Networking, Services and Ingress](https://www.pluralsight.com/labs/aws/configure-kubernetes-networking-services-and-ingress) — [KodeKloud · Kubernetes Networking Deep Dive](https://kodekloud.com/courses/kubernetes-networking) — [Video](https://www.youtube.com/watch?v=YPoXmHyGpZE) — [Video 2](https://www.youtube.com/watch?v=JGQNQuFzgbg) — [Docs](https://docs.tigera.io/calico/latest)
- [ ] kube-proxy modes (iptables/ipvs); Service implementation detail — [Pluralsight · CKA: Network Policies and Traffic Management](https://www.pluralsight.com/courses/cka-kubernetes-network-policies-traffic-management) — [Pluralsight Lab · Configure Networking, Services and Ingress](https://www.pluralsight.com/labs/aws/configure-kubernetes-networking-services-and-ingress) — [KodeKloud · Kubernetes Networking Deep Dive](https://kodekloud.com/courses/kubernetes-networking) — [Video](https://www.youtube.com/watch?v=lkXLsD6-4jA) — [Video 2](https://www.youtube.com/watch?v=m5iq9whaRhc) — [Docs](https://kubernetes.io/docs/reference/networking/virtual-ips)
- [ ] DNS deep dive: CoreDNS config, custom records, ndots/resolv.conf — [Pluralsight · CKA: Network Policies and Traffic Management](https://www.pluralsight.com/courses/cka-kubernetes-network-policies-traffic-management) — [Pluralsight Lab · Configure Networking, Services and Ingress](https://www.pluralsight.com/labs/aws/configure-kubernetes-networking-services-and-ingress) — [KodeKloud · Kubernetes Networking Deep Dive](https://kodekloud.com/courses/kubernetes-networking) — [Video](https://www.youtube.com/watch?v=9TosJ-z9x6Y) — [Video 2](https://www.youtube.com/watch?v=VcWpZoRAQXE) — [Docs](https://coredns.io/manual/toc/)
- [ ] Cilium eBPF datapath: socket-level load balancing, kube-proxy replacement, L3/L4/L7 policy enforcement — [KodeKloud · Cilium Certified Associate (CCA)](https://kodekloud.com/courses/cilium-certified-associate-cca) — [KodeKloud · Kubernetes Networking Deep Dive](https://kodekloud.com/courses/kubernetes-networking) — [Docs](https://docs.cilium.io/en/stable/)
- [ ] Cilium Hubble observability: L3/L4/L7 flow visibility, `hubble observe`, UI and metrics — [KodeKloud · Cilium Certified Associate (CCA)](https://kodekloud.com/courses/cilium-certified-associate-cca) — [Docs](https://docs.cilium.io/en/stable/)

## Deliverable
- labs/networking/ + packet-flow notes + Cilium eBPF/Hubble notes

## Exit check
- [ ] Trace a packet Pod-to-Pod and Pod-to-Service and document it — [Docs](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
- [ ] Explain how Cilium's eBPF datapath replaces kube-proxy and inspect flows with Hubble — [Docs](https://docs.cilium.io/en/stable/)

> Mark topics `[x]` as you finish them and commit this page to track progress.
