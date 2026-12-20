# Kubernetes DRA with NVIDIA GPUs

**Six GPUs. Three Pods. Why does one stay Pending?**

Each Pod asks for one H100. Only two devices match, even though four other GPUs are idle. This lab shows how Kubernetes Dynamic Resource Allocation (DRA) makes that decision.

[Install DRA](#install-dra-for-the-simulated-gpu-lab) · [Driver commands](#3-install-the-nvidia-dra-driver) · [Try one claim](#2-request-one-h100) · [Scale to three Pods](#4-predict-what-happens-next)

## The cluster

```mermaid
flowchart TD
    C["Control plane · 0 GPUs"]
    C --> W1["Worker 1 · H100"]
    C --> W2["Worker 2 · A100"]
    C --> W3["Worker 3 · H200"]
    W1 --> H["2 eligible GPUs"]
    W2 --> A["2 other GPUs"]
    W3 --> B["2 other GPUs"]
    style H fill:#d1fae5,stroke:#059669,color:#064e3b
    style A fill:#e2e8f0,stroke:#64748b,color:#1e293b
    style B fill:#e2e8f0,stroke:#64748b,color:#1e293b
```

Worker numbers identify roles in the diagram. The manifests work regardless of hostnames. NVIDIA Mokka simulates the GPUs, including a custom H200 profile. Kubernetes performs real scheduling. The containers sleep so you can inspect allocation without running inference.

## How DRA works

```mermaid
flowchart TD
    D["NVIDIA DRA driver"] -->|publishes| S["ResourceSlice · inventory"]
    T["ResourceClaimTemplate"] -->|creates one per Pod| R["ResourceClaim · one GPU"]
    P["Pod"] -->|references| R
    R -->|selects| C["DeviceClass · H100 only"]
    S --> K["Kubernetes scheduler"]
    C --> K
    R --> K
    K -->|allocates| G["A matching GPU on a worker"]
```

Start with a claim you create yourself. Then let Kubernetes create one for every replica. Run the commands in order from the repository root. Use a fresh lab namespace for the demo.

## Install DRA for the simulated GPU lab

Run commands from the repository root in Ubuntu or WSL with Docker, kind, kubectl and Helm. Use a disposable lab. Mokka installs privileged components on selected nodes. No physical GPU is required.

## 1. Choose a cluster

For a fresh lab, use a kind release with a Kubernetes 1.35 or newer default node image and containerd 2.x. These commands create a separate cluster and leave any existing `ak` cluster intact.

```bash
kind create cluster --name dra-video --config lab/kind.yaml --wait 5m
kubectl config current-context
kubectl get nodes -L gpu-type
kubectl api-resources --api-group=resource.k8s.io
```

For an existing disposable lab, skip cluster creation and verify the context and labels. Each model must match exactly one worker. Keep the control plane unlabelled. If you previously patched fake GPU counters into the nodes, prefer the fresh cluster to avoid advertising the same GPUs twice.

```bash
kubectl config current-context
kubectl get nodes -L gpu-type
```

If labels are missing, use the names printed by kubectl. Stock kind calls the first worker `ak-worker` when the cluster is named `ak`. Substitute `ak-worker1` if that is its registered name.

```bash
kubectl label node ak-worker gpu-type=h100
kubectl label node ak-worker2 gpu-type=a100
kubectl label node ak-worker3 gpu-type=h200
```

## 2. Give each worker two simulated devices

The three Helm releases use separate node selectors. H100 and A100 use built-in profiles. H200 uses [a minimal custom profile](lab/h200.yaml) for this scheduling demo. It approximates device identity and memory. Verify the reported models before recording.

```bash
CHART=oci://ghcr.io/nvidia/k8s-test-infra/chart/nvml-mock

helm install mock-h100 "$CHART" -n mokka --create-namespace -f lab/mokka.yaml \
  --set gpu.profile=h100 --set nodeSelector.gpu-type=h100 --wait

helm install mock-a100 "$CHART" -n mokka -f lab/mokka.yaml \
  --set gpu.profile=a100 --set nodeSelector.gpu-type=a100 --wait

helm install mock-h200 "$CHART" -n mokka -f lab/mokka.yaml \
  --set gpu.profile=h100 --set-file gpu.customConfig=lab/h200.yaml \
  --set nodeSelector.gpu-type=h200 --wait

kubectl get pods -n mokka -o wide
```

The custom configuration replaces the H100 base profile on the third release. Expect one mock Pod on each worker.

## 3. Install the NVIDIA DRA driver

Kubernetes 1.37 already includes the DRA API. The NVIDIA driver discovers devices through Mokka and publishes ResourceSlices. Run this once after all three mock Pods are Ready.

Check the selected nodes first. Continue only if this lists exactly the three workers.

```bash
kubectl get nodes -l 'gpu-type in (h100,a100,h200)' -L gpu-type
```

Label the workers and install the Helm chart. The driver root and discovery override below are for the simulated lab.

```bash
kubectl label nodes -l 'gpu-type in (h100,a100,h200)' nvidia.com/gpu.present=true --overwrite
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update nvidia
helm install nvidia-dra nvidia/dra-driver-nvidia-gpu \
  --version 0.5.0 -n nvidia --create-namespace \
  --set nvidiaDriverRoot=/var/lib/nvml-mock/driver \
  --set gpuResourcesEnabledOverride=true \
  --set resources.computeDomains.enabled=false \
  --wait --timeout 5m
```

## 4. Verify the installation

```bash
helm status nvidia-dra -n nvidia
kubectl get daemonsets -n nvidia

kubectl get pods -n nvidia -o wide
kubectl get deviceclass gpu.nvidia.com
kubectl get resourceslices
```

Expect the kubelet plugin DaemonSet to show 3 desired and 3 ready. Check that the GPU slices cover all three workers before starting the demo. If a model is missing, check the Pod placement above and run `kubectl get resourceslices -o yaml`. A node label alone cannot create a DRA device. The custom H200 profile has not been verified on a running cluster.

## 1. Show the inventory

```bash
kubectl config current-context
kubectl get nodes -L gpu-type
kubectl get resourceslices -o custom-columns='NODE:.spec.nodeName,DRIVER:.spec.driver,DEVICES:.spec.devices[*].name,MODELS:.spec.devices[*].attributes.productName.string'
```

Look for two H100s, two A100s and two H200s across three workers. Count devices across slices. If you only see node labels, finish the [installation](#install-dra-for-the-simulated-gpu-lab) first.

## 2. Request one H100

Open [the DeviceClass](demo/01-deviceclass.yaml). The expression checks the product name published by the NVIDIA driver. The [claim](demo/02-claim.yaml) asks for one matching device.

```bash
kubectl create namespace dra-demo
kubectl apply -f demo/01-deviceclass.yaml
kubectl apply -f demo/02-claim.yaml
kubectl get resourceclaims -n dra-demo
```

A claim can wait for a consumer. Now create [the Pod](demo/03-pod.yaml) and inspect the allocation.

```bash
kubectl apply -f demo/03-pod.yaml
kubectl wait -n dra-demo --for=condition=Ready pod/first-pod --timeout=120s
kubectl get pods -n dra-demo -o wide
kubectl describe resourceclaim one-h100 -n dra-demo
```

**On camera** Point out the driver, pool and device under Allocation. The Pod has no node selector. The scheduler used the requested device class to choose a suitable worker.

Release the first GPU before moving on.

```bash
kubectl delete -f demo/03-pod.yaml
kubectl delete -f demo/02-claim.yaml
```

## 3. Give each replica its own GPU

The [template](demo/04-template.yaml) repeats the same request. The [Deployment](demo/05-deployment.yaml) references it once in the Pod spec.

```bash
kubectl apply -f demo/04-template.yaml
kubectl apply -f demo/05-deployment.yaml
kubectl rollout status deployment/gpu-app -n dra-demo --timeout=120s
kubectl get pods -n dra-demo -o wide
kubectl get resourceclaims -n dra-demo
```

Expect two running Pods and two allocated claims on the H100 worker.

## 4. Predict what happens next

Ask viewers how many more replicas can run on the four idle GPUs.

```bash
kubectl scale deployment/gpu-app -n dra-demo --replicas=3
kubectl get pods -n dra-demo -o wide
kubectl get resourceclaims -n dra-demo
kubectl get events -n dra-demo --field-selector reason=FailedScheduling
```

Give the scheduler a few seconds, then repeat the checks. Expected result in an otherwise idle lab:

| Replica | Claim | Pod |
| --- | --- | --- |
| First | One H100 | Running |
| Second | The other H100 | Running |
| Third | Waiting for an H100 | Pending |

The A100 and H200 devices do not match the H100 selector. Check the scheduling event to rule out other causes. An image pull failure happens after scheduling and indicates a different problem.

## 5. Reset the demo

These commands remove the demo resources and keep the drivers installed.

```bash
kubectl delete -f demo/05-deployment.yaml
kubectl delete -f demo/04-template.yaml
kubectl delete -f demo/01-deviceclass.yaml
kubectl delete namespace dra-demo
```

Further reading • [Kubernetes DRA objects](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/) · [NVIDIA DRA driver](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu)

## Optional teardown

After cleaning up the demo, delete only the disposable cluster you created here. This removes everything in that cluster.

```bash
kind delete cluster --name dra-video
```

References • [NVIDIA Mokka DRA guide](https://nvidia.github.io/k8s-test-infra/guides/dra/) · [Mock chart settings](https://nvidia.github.io/k8s-test-infra/helm-chart/) · [Custom profiles](https://nvidia.github.io/k8s-test-infra/configuration/)
