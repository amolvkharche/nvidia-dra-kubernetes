# Kubernetes DRA with NVIDIA GPUs

**Why does the third Pod stay Pending when four GPUs are idle?**

Use Kubernetes Dynamic Resource Allocation (DRA) to request one H100 per Pod. Start with a single Pod, then scale a Deployment and inspect which devices Kubernetes assigns.

[Set up simulated GPUs](#1-prepare-the-workers) · [Install the driver](#3-install-the-nvidia-dra-driver) · [Run the demo](#5-request-one-h100)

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

NVIDIA Mokka simulates six GPUs. Kubernetes schedules the Pods, which sleep so you can inspect device assignments without running inference.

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

The driver lists devices in ResourceSlices. A DeviceClass filters them by model. A ResourceClaim requests a device, and a ResourceClaimTemplate creates a separate claim for each Pod.

## 1. Prepare the workers

Use a dedicated test cluster with Kubernetes 1.35+, three Linux workers, containerd 2.x with NRI and CDI enabled, kubectl and Helm. Mokka needs privileged access. Use workers without an existing GPU stack. Run commands from the repository root.

```bash
kubectl config current-context
kubectl get nodes -L gpu-type
kubectl api-resources --api-group=resource.k8s.io
```

Replace the three example names with your worker names. Skip labels already in place. Leave the control plane unlabelled.

```bash
kubectl label node worker-1 gpu-type=h100
kubectl label node worker-2 gpu-type=a100
kubectl label node worker-3 gpu-type=h200
kubectl get nodes -l 'gpu-type in (h100,a100,h200)' -L gpu-type
```

Continue when each model appears on exactly one worker.

## 2. Install Mokka

Each release provides two simulated GPUs on one worker. The [custom H200 profile](lab/h200.yaml) replaces the H100 defaults on the third worker.

```bash
CHART=oci://ghcr.io/nvidia/k8s-test-infra/chart/nvml-mock

helm install mock-h100 "$CHART" -n mokka --create-namespace -f lab/mokka.yaml \
  --set gpu.profile=h100 --set nodeSelector.gpu-type=h100 --wait

helm install mock-a100 "$CHART" -n mokka -f lab/mokka.yaml \
  --set gpu.profile=a100 --set nodeSelector.gpu-type=a100 --wait

helm install mock-h200 "$CHART" -n mokka -f lab/mokka.yaml \
  --set gpu.profile=h100 --set-file gpu.customConfig=lab/h200.yaml \
  --set nodeSelector.gpu-type=h200 --wait
```

**Check Mokka before installing the driver.** Each DaemonSet should have one ready Pod on its assigned worker.

```bash
kubectl get daemonsets -n mokka
kubectl get pods -n mokka -o wide
```

If a DaemonSet has zero desired Pods, check the worker labels. If a Pod is still starting, wait for it to become Ready. Without Mokka's driver files, the NVIDIA plugin can stay at `Init:0/1`.

## 3. Install the NVIDIA DRA driver

These Helm settings point the driver at the simulated devices. If the release already exists, skip to verification.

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

## 4. Verify the GPU inventory

```bash
helm status nvidia-dra -n nvidia
kubectl get daemonsets -n nvidia
kubectl get pods -n nvidia -o wide
kubectl get deviceclass gpu.nvidia.com
kubectl get resourceslices -o custom-columns='NODE:.spec.nodeName,DRIVER:.spec.driver,DEVICES:.spec.devices[*].name,MODELS:.spec.devices[*].attributes.productName.string'
```

Expect three ready plugin Pods and two devices per model. If a model is missing, check the Mokka Pod on that worker and inspect `kubectl get resourceslices -o yaml`.

## 5. Request one H100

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

Look for the driver, pool and device under Allocation. The Pod has no node selector. The scheduler used the requested device class to choose a suitable worker.

Release the first GPU before moving on.

```bash
kubectl delete -f demo/03-pod.yaml
kubectl delete -f demo/02-claim.yaml
```

## 6. Give each replica its own GPU

The [template](demo/04-template.yaml) repeats the same request. The [Deployment](demo/05-deployment.yaml) references it once in the Pod spec.

```bash
kubectl apply -f demo/04-template.yaml
kubectl apply -f demo/05-deployment.yaml
kubectl rollout status deployment/gpu-app -n dra-demo --timeout=120s
kubectl get pods -n dra-demo -o wide
kubectl get resourceclaims -n dra-demo
```

Expect two running Pods and two allocated claims on the H100 worker.

## 7. Scale to three Pods

```bash
kubectl scale deployment/gpu-app -n dra-demo --replicas=3
kubectl get pods -n dra-demo -o wide
kubectl get resourceclaims -n dra-demo
kubectl get events -n dra-demo --field-selector reason=FailedScheduling
```

Give the scheduler a few seconds, then repeat the checks. In an idle lab, expect the following results.

| Replica | Claim | Pod |
| --- | --- | --- |
| First | One H100 | Running |
| Second | The other H100 | Running |
| Third | Waiting for an H100 | Pending |

The A100 and H200 devices do not match the H100 selector. Check the scheduling event to rule out other causes. An image pull failure happens after scheduling and indicates a different problem.

## 8. Clean up

Remove the demo namespace and DeviceClass. This deletes everything in `dra-demo` and leaves the drivers installed.

```bash
kubectl delete namespace dra-demo
kubectl delete -f demo/01-deviceclass.yaml
```

[How Kubernetes DRA works](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/) · [NVIDIA Mokka setup](https://nvidia.github.io/k8s-test-infra/guides/dra/)
