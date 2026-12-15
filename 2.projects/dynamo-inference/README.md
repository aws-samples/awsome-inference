# Dynamo Inference on AWS

This repository provides production-ready container images and deployment manifests for running [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) inference workloads on AWS infrastructure with high-performance EFA networking.

---

## Overview

### What is NVIDIA Dynamo?

NVIDIA Dynamo is an open-source inference runtime designed for serving large language models (LLMs) at scale. It provides a disaggregated architecture that separates the prefill and decode phases of LLM inference, enabling each phase to scale independently across multiple GPU nodes for optimal resource utilization.

### How Dynamo Differs from Other Inference Solutions

Dynamo introduces a distributed inference approach that separates traditionally coupled inference stages. This design allows organizations to achieve better cost-performance ratios compared to monolithic inference servers. Key characteristics include:

- **Disaggregated prefill and decode** — The computationally intensive prefill phase and memory-bound decode phase run on separate GPU pools
- **KV-cache transfer** — Efficiently moves key-value cache tensors between nodes using high-bandwidth EFA interconnects
- **Multiple backend support** — Compatible with TensorRT-LLM, vLLM, and other inference backends
- **Kubernetes-native** — Designed for cloud-native deployments on Amazon EKS and HyperPod

Optional GPU-direct communication patterns using NIXL (NVIDIA Inference Xfer Library) and UCX can be enabled for maximum performance when available.

---

## Inference Modes

### Aggregated Inference

Aggregated inference runs the full inference pipeline (prefill and decode) on a single node or tightly coupled GPU set. This deployment model offers:

- All inference phases execute on the same GPU(s)
- No inter-node KV-cache transfer overhead
- Simpler deployment and debugging
- Suitable for smaller models or lower-throughput scenarios

Use aggregated inference when starting with Dynamo or when workload characteristics don't require phase separation.

### Disaggregated Inference

Disaggregated inference separates the prefill and decode phases across different GPU pools. This repository demonstrates how to:

- Run prefill workers on compute-optimized nodes (handling prompt processing)
- Run decode workers on memory-bandwidth-optimized nodes (handling token generation)
- Transfer KV-cache between phases using EFA's high-bandwidth networking

Choose disaggregated inference for production workloads with high request concurrency, large context lengths, or when independent scaling of each phase provides cost benefits.

---

## Architecture Summary

The following diagram illustrates the high-level components in a disaggregated Dynamo deployment on AWS instances with supported GPUs:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           Client Requests                               │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     Dynamo Frontend Service                             │
│                  (HTTP API - No GPU Required)                           │
└───────────────┬─────────────────────────────────────────┬───────────────┘
                │                                         │
                ▼                                         ▼
┌───────────────────────────────┐     ┌───────────────────────────────────┐
│       Prefill Workers         │     │        Decode Workers             │
│  ┌─────────────────────────┐  │     │  ┌─────────────────────────────┐  │
│  │   GPU Instance          │  │     │  │   GPU Instance              │  │
│  │   Supported GPUs        │  │     │  │   Supported GPUs            │  │
│  │   EFA Adapters          │  │     │  │   EFA Adapters              │  │
│  └─────────────────────────┘  │     │  └─────────────────────────────┘  │
└───────────────┬───────────────┘     └───────────────┬───────────────────┘
                │                                     │
                └──────────────────┬──────────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │     KV-Cache Transfer        │
                    │   (EFA / UCX / NIXL)         │
                    └──────────────────────────────┘
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │    FSx for Lustre Storage    │
                    │    (Model Weights & Engines) │
                    └──────────────────────────────┘
```

---

## Dynamo Inference on AWS

To leverage disaggregated inference on AWS, [Elastic Fabric Adapter (EFA)](https://aws.amazon.com/hpc/efa/) provides the critical high-bandwidth, low-latency networking required for efficient KV-cache transfer between nodes. This repository provides:

- **Base EFA image** with optimized drivers, libraries, and NCCL configuration
- **Dynamo runtime images** with TensorRT-LLM and backend support
- **Production-ready Kubernetes manifests** for EKS deployment
- **Automated build scripts** for custom container images
- **SSH-enabled images** for distributed training and multi-node operations

Deployment targets include:

| Platform | Description |
|----------|-------------|
| Amazon EKS | Managed Kubernetes with GPU node pools and autoscaling |
| Amazon SMHP with EKS | Enhanced EKS with integrated cluster lifecycle management |
| Amazon SMHP with SLURM | HPC-style Slurm scheduling on Sagemaker |

---

## Prerequisites

Before deploying these examples, ensure you have:

- AWS account with permissions for EC2, EKS, ECR, and VPC resources
- Docker or compatible container runtime installed locally
- Access to EC2 instances with supported GPUs and EFA
- Amazon EKS cluster (version 1.28+) with GPU-enabled node groups
- kubectl configured for cluster access
- Helm 3.x installed
- AWS CLI v2 configured
- (Optional) NVIDIA Container Toolkit for local builds

---

## AWS Services Used

This solution leverages the following AWS services:

| Service | Purpose |
|---------|---------|
| Amazon EC2  | GPU compute instances with supported GPUs for inference workloads |
| Elastic Fabric Adapter (EFA) | High-bandwidth low-latency networking for KV-cache transfer |
| Amazon ECR | Container image registry for storing Docker images |
| Amazon EKS | Kubernetes orchestration platform |
| FSx for Lustre | High-performance parallel filesystem for model storage |
| Amazon VPC | Network isolation and security groups |

---

## Build

### Supported Architectures

| Architecture | Status |
|--------------|--------|
| x86_64 (amd64) | ✅ Fully Supported |
| ARM64 (Graviton) | 🚧 Not tested |

### Versions

The images follow the versions that NVIDIA Dynamo 1.7.1 pins in `container/context.yaml`.

| Component | Version |
| --- | --- |
| NVIDIA Dynamo (`ai-dynamo`) | 1.7.1 |
| TensorRT-LLM (runtime base `nvcr.io/nvidia/tensorrt-llm/release`) | 1.4.0rc2 |
| vLLM (runtime base `vllm/vllm-openai`) | 0.33.0 |
| NIXL | 1.5.2 |
| UCX | 1.22.0 |
| EFA installer (libfabric 2.7.0) | 1.51.0 |
| NCCL / aws-ofi-nccl | 2.32.7 / 1.23.0 |
| GDRCopy | 2.5.2 |
| CUDA base (`nvcr.io/nvidia/cuda-dl-base`) | 26.02-cuda13.1 |
| NeMo RL (`nvcr.io/nvidia/nemo-rl`) / nvidia-resiliency-ext | 0.8.0 / 0.6.0 |

NVIDIA also publishes EFA-enabled Dynamo runtime images on NGC, for example
`nvcr.io/nvidia/ai-dynamo/tensorrtllm-runtime:1.7.1-efa`. Use them when you do not need to change
the networking stack. The images in this project add `nixlbench`, the NCCL tests and a source
build of NIXL and UCX against EFA.

### Images

| Dockerfile | Image | Contents |
| --- | --- | --- |
| `Dockerfile.efa` | `aws-efa-dynamo` | EFA, libfabric, UCX, NIXL with UCX and libfabric plugins, `nixlbench`, NCCL, aws-ofi-nccl, NCCL tests, GDRCopy, Abseil and gRPC built from source |
| `Dockerfile.dynamo-trtllm-efa` | `dynamo-trtllm-efa` | TensorRT-LLM release image with the EFA stack, UCX and NIXL from `Dockerfile.efa`, and Dynamo |
| `Dockerfile.dynamo-vllm-efa` | `dynamo-vllm-efa` | vLLM image with the EFA stack, UCX and NIXL from `Dockerfile.efa`, and Dynamo |
| `Dockerfile.nemo-rl-nvrx` | `nemo-rl-nvrx` | NeMo RL release image (already EFA-enabled) with nvidia-resiliency-ext (`ft_launcher`) and PEFT |

### Build

`build.sh` builds the base image first and passes it to the runtime images. Set the CUDA
architecture of the base image for your GPUs, for example `86` for A10G (g5) or `90` for H100 (p5):

```bash
./build.sh -b efa -a 86            # base image only
./build.sh -b trtllm -a 86         # base image (if missing) and TensorRT-LLM runtime
./build.sh -b vllm -a 86           # base image (if missing) and vLLM runtime
./build.sh -b nemo-rl-nvrx         # NeMo RL with NVRx (no base image needed)
./build.sh -a 86 -r public.ecr.aws/<alias> -t 1.7.1 -p   # build everything and push
```

Building the base image takes about 40 minutes on a 64-vCPU instance. The TensorRT-LLM, vLLM and
NeMo RL images reuse NVIDIA release images and take minutes, plus the time to pull those images
(19 GB, 11 GB and 45 GB compressed).

### Instances without GPUDirect RDMA over EFA

g5, g6 and g6e instances support EFA, but not GPUDirect RDMA. Set these variables in the pod spec so
UCX copies GPU buffers through host memory and still sends them over EFA (SRD):

```yaml
env:
- name: UCX_IB_GPU_DIRECT_RDMA
  value: "no"
- name: FI_EFA_USE_DEVICE_RDMA
  value: "0"
```

---

## Run

### Quick Start (5 minutes)

#### 1. Prepare Environment

```bash
export NAMESPACE=default
export RELEASE_VERSION=1.7.1
```

#### 2. Install Dynamo Platform

Starting with Dynamo 1.x, one Helm chart installs the operator, and the operator manages the
Dynamo CRDs. Dynamo components discover each other through the Kubernetes API, so etcd and NATS
are not required.

```bash
helm fetch https://helm.ngc.nvidia.com/nvidia/ai-dynamo/charts/dynamo-platform-${RELEASE_VERSION}.tgz
helm install dynamo-platform dynamo-platform-${RELEASE_VERSION}.tgz --namespace ${NAMESPACE}
kubectl get crd | grep nvidia.com
```

#### 3. Configure Storage

```bash
# Edit FSx configuration with your subnet and security group
vi 01-fsx-storage.yaml  # Replace subnet-xxx and sg-xxx

# Apply storage configuration
kubectl apply -f 01-fsx-storage.yaml

# Verify PVC binding
kubectl get pvc fsx-claim -n ${NAMESPACE}
```

#### 4. Deploy Inference

```bash
# Apply engine configuration
kubectl apply -f 02-engine-config.yaml

# Deploy disaggregated inference
kubectl apply -f 03-dynamo-deployment.yaml

# Monitor deployment (wait 10-15 minutes for model loading)
watch kubectl get pods -n ${NAMESPACE}
```

#### 5. Test Deployment

```bash
# Health check
kubectl run -it --rm test --image=curlimages/curl -- \
  curl http://dynamo-disaggregated-frontend.default.svc.cluster.local:8000/health | jq .

# Generate completion
curl -X POST http://dynamo-disaggregated-frontend.default.svc.cluster.local:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
  "model": "meta-llama/Llama-3.2-3B",
  "prompt": "Explain quantum computing:",
  "max_tokens": 50
  }' | jq .
```

For detailed deployment instructions, refer to **DEPLOYMENT_GUIDE.md**.

---

## Configuration

### Backend Options for KV-Cache Transfer

#### DEFAULT (UCX with EFA) - Recommended
```yaml
cache_transceiver_config:
  backend: default
```
- Automatically configures UCX with AWS EFA
- Production-ready with optimal compatibility
- No additional configuration required

#### NIXL (GPU-Direct)
```yaml
cache_transceiver_config:
  backend: nixl
```
- NVIDIA Inference Xfer Library for GPU-direct transfers
- Requires compatible GPU architecture
- Best performance for supported configurations

#### Switching Backends

```bash
# Edit ConfigMap
kubectl edit configmap trtllm-engine-config

# Restart workers to apply changes
kubectl rollout restart deployment/dynamo-disaggregated-backend-prefill
kubectl rollout restart deployment/dynamo-disaggregated-backend-decode
```

---

## Troubleshooting

### Common Issues

#### `ibv_reg_mr ... failed: Invalid argument` on g5, g6 or g6e

```
UCX  ERROR ibv_reg_mr(address=..., length=..., access=0x1) failed: Invalid argument
UCX  ERROR failed to register address ... (cuda) ... on md[5]=rdmap0s29: Input/output error
```

**Cause:** the instance type has no GPUDirect RDMA over EFA, and UCX tries to register GPU memory
with the EFA device. KV-cache transfers between prefill and decode workers hang.

**Solution:** set `UCX_IB_GPU_DIRECT_RDMA=no` (see above).

#### `MPI_Init` fails with `opal_shmem_base_select failed`

**Cause:** an Open MPI 4 from the EFA installer is on the library path of an image whose `mpi4py`
is built against Open MPI 5. The TensorRT-LLM and vLLM Dockerfiles copy only `/opt/amazon/efa`
and `/opt/amazon/ofi-nccl` for this reason.

#### NIXL build: `Your Abseil version is too old`

**Cause:** Ubuntu 24.04 `libgrpc-dev` installs an Abseil without `absl_log`. `Dockerfile.efa`
builds Abseil and gRPC from source, as NIXL `contrib/Dockerfile` does.

#### Pod fails on a CPU node with `failed to initialize NVML: Driver Not Loaded`

**Cause:** the CUDA images set `NVIDIA_VISIBLE_DEVICES=all`, so the NVIDIA container runtime
needs a GPU node. Pin the pod, including the Dynamo frontend, to GPU instance types.

---

## References

| Resource | Link |
|----------|------|
| NVIDIA Dynamo GitHub | [https://github.com/ai-dynamo/dynamo](https://github.com/ai-dynamo/dynamo) |
| NVIDIA Dynamo Documentation | [https://docs.nvidia.com/dynamo](https://docs.nvidia.com/dynamo) |
| AWS EFA Documentation | [https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html) |
| Amazon EKS User Guide | [https://docs.aws.amazon.com/eks/latest/userguide/](https://docs.aws.amazon.com/eks/latest/userguide/) |
| AWS GPU Instances | [https://aws.amazon.com/ec2/instance-types/#Accelerated_Computing](https://aws.amazon.com/ec2/instance-types/#Accelerated_Computing) |
| TensorRT-LLM | [https://github.com/NVIDIA/TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) |
| FSx for Lustre | [https://aws.amazon.com/fsx/lustre/](https://aws.amazon.com/fsx/lustre/) |
| Awesome Distributed Training | [https://github.com/aws-samples/awsome-distributed-training](https://github.com/aws-samples/awsome-distributed-training) |

---

## License

This library is licensed under the MIT-0 License. See the [LICENSE](../../LICENSE) file for details.

---

## Contributing

[Contributions](../../CONTRIBUTING.md) are welcome. Please submit issues and pull requests following standard GitHub practices. 

---

**Last Updated:** November 2025
