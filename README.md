# k8s-chaos-experiments

Personal collection of Chaos Mesh / Litmus experiment manifests that I use
for poking at test clusters. Nothing here is meant to be run against
production.

## Layout

    network/   NetworkChaos: partition, latency
    pod/       PodChaos: pod-failure, pod-kill
    litmus/    Litmus ChaosEngine: pod-delete
    stress/    StressChaos: cpu (commented example)

## Prerequisites

- Chaos Mesh installed in the cluster
- for `litmus/`: Litmus operator, the `pod-delete` ChaosExperiment and a
  `pod-delete-sa` service account with the RBAC from the Litmus docs, all in
  the app namespace
- a `chaos-testing` namespace for the chaos objects
- target workloads in the `shop` namespace labelled `app=<name>`
  (change the selectors to match your apps)

## How to apply

    kubectl create namespace chaos-testing
    kubectl apply -f network/network-delay.yaml

Check what is running:

    kubectl -n chaos-testing get networkchaos,podchaos,stresschaos
    kubectl -n chaos-testing describe networkchaos api-latency

Stop an experiment early by deleting it:

    kubectl delete -f network/network-delay.yaml

Most experiments have a `duration`; after it Chaos Mesh recovers the targets
on its own. `pod-kill` is one-shot and has no duration.
