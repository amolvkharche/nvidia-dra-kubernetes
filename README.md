# Kubernetes DRA with NVIDIA GPUs

## What is DRA?
Dynamic Resource Allocation (DRA) is a Kubernetes mechanism that allows workloads to request hardware resources based on their specific attributes and requirements.

Using DRA, applications can request devices based on characteristics such as:
- GPU model
- GPU memory
- GPU architecture
- CUDA compute capability
- MIG profile

## Why do we need DRA?
Traditionally, when requesting a GPU in Kubernetes, we specify:
```bash
resources:
  limits:
    nvidia.com/gpu: 1
```
But what happens when your Kubernetes cluster contains different GPU models?
- NVIDIA A100
- NVIDIA H100
- NVIDIA H200
The above request specifies only the number of GPUs.

To select a particular GPU model, we traditionally use node selectors or node affinity.
```
nodeSelector:
  nvidia.com/gpu.product: NVIDIA-H100
resources:
  limits:
    nvidia.com/gpu: 1
```
DRA allows us to define hardware requirements using DeviceClasses and ResourceClaims.

[Prepare the workers](#prepare-the-workers) ·
[Install the driver](#install-the-nvidia-dra-driver) ·
[Run the demo](#create-device-classes)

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

## Prepare the workers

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

## Install the NVIDIA DRA driver

These Helm settings point the driver at the simulated devices. If the release already exists, skip to verification.

```bash
kubectl label nodes -l 'gpu-type in (h100,a100,h200)' nvidia.com/gpu.present=true --overwrite
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update nvidia
helm install dra-driver-nvidia-gpu oci://registry.k8s.io/dra-driver-nvidia/charts/dra-driver-nvidia-gpu \
    --version 0.5.1 \
    --create-namespace \
    --namespace dra-driver-nvidia-gpu \
    --set gpuResourcesEnabledOverride=true \
    --set nvidiaDriverRoot=/run/nvidia/driver \
    --set resources.gpus.enabled=true \
    --set resources.computeDomains.enabled=false
```

## Verify the GPU inventory

```bash
helm status dra-driver-nvidia-gpu -n dra-driver-nvidia-gpu
kubectl get daemonsets -n dra-driver-nvidia-gpu
kubectl get pods -n dra-driver-nvidia-gpu -o wide
kubectl get deviceclass
kubectl get resourceslices -o custom-columns='NODE:.spec.nodeName,DRIVER:.spec.driver,DEVICES:.spec.devices[*].name,MODELS:.spec.devices[*].attributes.productName.string'
```


## Create device classes

Each DeviceClass uses a CEL expression to filter GPUs based on the product name and device type published by the NVIDIA DRA driver. Creating a DeviceClass does not allocate or reserve a GPU

```bash
kubectl create namespace dra-demo
kubectl apply -f demo/a100.yaml
kubectl apply -f demo/h100.yaml
kubectl apply -f demo/h200.yaml
kubectl get deviceclasses
```

### Create resource claim and pod

```bash
kubectl apply -f demo/a100-resourceclaim.yaml
kubectl get resourceclaims -n dra-demo
kubectl apply -f demo/a100-pod.yaml
kubectl get pod -n dra-demo
```
### Remove resourceclaim and pod

```
kubectl delete -f demo/a100-pod.yaml
kubectl delete -f demo/a100-resourceclaim.yaml
kubectl get resourceclaims -n dra-demo
```

### Create resource claim template and Deployment

```bash
kubectl apply -f demo/a100-template.yaml
kubectl get resourceclaimtemplates -n dra-demo
kubectl apply -f demo/a100-deployment.yaml
kubectl get pod -n dra-demo
```

### Scale from one to two

```bash
kubectl scale deployment a100-demo -n dra-demo --replicas=2
kubectl get pods -n dra-demo -o wide
kubectl get resourceclaims -n dra-demo -o custom-columns='CLAIM:.metadata.name,POD:.metadata.ownerReferences[0].name,POOL:.status.allocation.devices.results[0].pool,DEVICE:.status.allocation.devices.results[0].device'
```

### Scale down and watch the extra Pod's claim disappear after Kubernetes cleans it up. Press Ctrl+C to stop watching.

```bash
kubectl scale deployment a100-demo -n dra-demo --replicas=1
kubectl get resourceclaims -n dra-demo -w
```

### Flexible GPU Scheduling Using CEL Expressions
In the previous example, the application was restricted to NVIDIA A100 GPUs. When both A100 GPUs were allocated.
However, some AI workloads can run on multiple GPU models.
Using CEL expressions with the logical OR operator (||), we can create a DeviceClass that accepts NVIDIA A100, H100 or H200 GPUs.

```
kubectl scale deployment a100-demo  -n dra-demo --replicas=3
kubectl get pods -n dra-demo -o wide
kubectl get resourceclaims -n dra-demo
```
The third Pod remains in the Pending state because both A100 GPUs are already allocated. Although four other GPUs are available, they do not satisfy the A100 DeviceClass selection criteria.
```
kubectl apply -f demo/multi-gpu-deviceclass.yaml
kubectl apply -f demo/multi-gpu-template.yaml
kubectl apply -f demo/multi-gpu-deployment.yaml

kubectl get pods -n dra-demo -o wide

kubectl get resourceclaims -n dra-demo \
  -o custom-columns='CLAIM:.metadata.name,POD:.metadata.ownerReferences[0].name,POOL:.status.allocation.devices.results[0].pool,DEVICE:.status.allocation.devices.results[0].device'
```

### Cleanup section
```
# Delete Deployments
kubectl delete -f demo/a100-deployment.yaml --ignore-not-found
kubectl delete -f demo/multi-gpu-deployment.yaml --ignore-not-found

# Delete ResourceClaimTemplates
kubectl delete -f demo/a100-template.yaml --ignore-not-found
kubectl delete -f demo/multi-gpu-template.yaml --ignore-not-found

# Delete standalone Pod and ResourceClaim
kubectl delete -f demo/a100-pod.yaml --ignore-not-found
kubectl delete -f demo/a100-resourceclaim.yaml --ignore-not-found

# Delete DeviceClasses
kubectl delete -f demo/a100.yaml --ignore-not-found
kubectl delete -f demo/h100.yaml --ignore-not-found
kubectl delete -f demo/h200.yaml --ignore-not-found
kubectl delete -f demo/multi-gpu-deviceclass.yaml --ignore-not-found
```
[How Kubernetes DRA works](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/dra-api/) · [NVIDIA Mokka setup](https://nvidia.github.io/k8s-test-infra/guides/dra/)
