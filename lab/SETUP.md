# Prepare the six simulated GPUs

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

The three Helm releases use separate node selectors. H100 and A100 use built-in profiles. H200 uses [a minimal custom profile](h200.yaml) for this scheduling demo. It approximates device identity and memory. Verify the reported models before recording.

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

## Optional teardown

After cleaning up the demo, delete only the disposable cluster you created here. This removes everything in that cluster.

```bash
kind delete cluster --name dra-video
```

References • [NVIDIA Mokka DRA guide](https://nvidia.github.io/k8s-test-infra/guides/dra/) · [Mock chart settings](https://nvidia.github.io/k8s-test-infra/helm-chart/) · [Custom profiles](https://nvidia.github.io/k8s-test-infra/configuration/)
