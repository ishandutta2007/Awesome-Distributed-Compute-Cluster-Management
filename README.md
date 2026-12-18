# Awesome-Distributed-Compute-Cluster-Management

# Top Distributed Compute Cluster Management Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Distributed AI/ML & Data Clusters, GPU & Batch Job Schedulers, Kubernetes Autoscalers, Spot Instance Orchestration & Serverless Compute Fabrics*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Distributed Compute Cluster Management**. These tools provision, auto-scale, bin-pack, and orchestrate distributed CPU and GPU compute clusters—enabling large-scale Apache Spark/Dask data processing, distributed Ray AI/ML training and inference, HPC batch scheduling, Spot/Preemptible node optimization, and multi-cloud compute brokering.

**Examples** include Databricks Cluster Management, Anyscale, Coiled, Cast AI, Spot by NetApp, Amazon EMR, Kubernetes (GKE/EKS), Modal, RunPod, and SkyPilot (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, distributed AI/data compute engines (Ray, Apache Spark, Dask), Kubernetes autoscalers and batch schedulers (Karpenter, Kueue, Volcano, KEDA), multi-cloud GPU orchestrators (SkyPilot, dstack), and HPC workload managers (Slurm) — ideal for ML infrastructure engineers, data platform teams, SREs, and HPC architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Cluster Management & Serverless Compute](https://databricks.com)**  
  Managed unified analytics and AI compute platform offering auto-scaling all-purpose and job clusters, Photon vectorized execution, GPU pools, and instant serverless SQL/notebook compute.

- **[Anyscale](https://anyscale.com)**  
  Managed cloud platform built by the creators of Ray for scaling distributed AI/ML training, fine-tuning, batch inference, and Ray Serve applications with automated cluster lifecycle and fault tolerance.

- **[Coiled](https://coiled.io)**  
  Cloud-hosted compute platform that spins up ephemeral, auto-scaling Dask and Python clusters in AWS, GCP, and Azure in seconds for large-scale tabular and scientific workloads.

- **[CAST AI](https://cast.ai)**  
  Autonomous Kubernetes automation and cost-optimization platform providing real-time node autoscaling, automated bin-packing, Spot instance fallback, and GPU workload optimization.

- **[Spot by NetApp (Ocean & Elastigroup)](https://spot.io)**  
  CloudOps automation platform using predictive analytics to run containerized and stateful compute clusters reliably on discounted Spot and Preemptible cloud instances.

- **[Amazon EMR (Elastic MapReduce)](https://amazon.com)**  
  Managed cloud big-data platform for running distributed Apache Spark, Hive, Presto, Trino, and Flink clusters across EC2, EKS, and serverless compute environments.

- **[Managed Kubernetes (Google GKE, Amazon EKS, Azure AKS)](https://google.com)**  
  Enterprise managed Kubernetes control planes offering node auto-provisioning, TPU/GPU slice scheduling, multi-cluster fleet management, and autoscaling compute tiers.

- **[Modal](https://modal.com)**  
  Serverless cloud compute platform allowing Python developers to run distributed GPU workloads, parallel batch jobs, and inference endpoints in milliseconds via simple code decorators.

- **[RunPod](https://runpod.io)**  
  Distributed GPU cloud platform providing on-demand and spot GPU pods, serverless autoscaling GPU endpoints, and custom container orchestration for AI training and inference.

- **[SkyPilot (Hosted / Managed Control Plane & Multi-Cloud Broker)](https://skypilot.co)**  
  Multi-cloud AI and batch compute orchestration layer that automatically finds the cheapest available GPUs/CPUs across clouds, provisions clusters, and handles spot preemptions.

## Open-Source GitHub Projects

- **[Ray (`ray-project/ray`)](https://github.com)**  
  Flagship open-source unified compute framework for scaling Python and AI workloads—providing distributed actors, Ray Train, Ray Data, Ray Tune, and Ray Serve across multi-node CPU/GPU clusters.

- **[Apache Spark](https://github.com)**  
  Industry-standard open-source unified analytics engine for large-scale distributed data processing, SQL, streaming, and ML across Kubernetes, YARN, and standalone clusters.

- **[Dask (`dask/dask` & `dask/distributed`)](https://github.com)**  
  Flexible open-source parallel computing library for Python that scales NumPy, pandas, and scikit-learn workflows from single laptops to thousand-node distributed clusters.

- **[SkyPilot (`skypilot-org/skypilot`)](https://github.com)**  
  Open-source framework for running LLMs, AI, and batch jobs on any cloud or Kubernetes cluster—automatically provisioning instances, syncing data, and recovering from spot preemptions.

- **[Karpenter (AWS / CNCF)](https://github.com)**  
  High-performance open-source Kubernetes node autoscaler that dynamically provisions right-sized, just-in-time compute instances (including Spot and GPU nodes) based on unschedulable pod constraints.

- **[Kueue (Kubernetes SIGs)](https://github.com)**  
  Kubernetes-native job queueing and resource quota manager that controls when distributed batch, AI/ML, and HPC jobs are admitted, suspended, or preempted across shared clusters.

- **[Volcano](https://github.com)**  
  CNCF open-source batch system built on Kubernetes offering gang scheduling, fair-share queues, topology-aware GPU scheduling, and native integrations for Spark, Ray, PyTorch, and TensorFlow.

- **[Apache YuniKorn](https://github.com)**  
  Lightweight, universal open-source resource scheduler for Kubernetes and big-data workloads providing hierarchical queues, resource fairness, and high-throughput pod scheduling.

- **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com)**  
  CNCF graduated open-source component enabling event-driven autoscaling (including scale-to-zero) for distributed worker clusters based on Kafka lag, SQS queues, Prometheus metrics, and GPU utilization.

- **[KubeRay](https://github.com)**  
  Official open-source Kubernetes operator for deploying and managing the full lifecycle of `RayCluster`, `RayJob`, and `RayService` resources with autoscaling and fault tolerance.

- **[Spark on Kubernetes Operator (`kubeflow/spark-operator`)](https://github.com)**  
  Kubernetes operator simplifying the declarative specification, submission, monitoring, and dynamic executor scaling of Apache Spark applications on Kubernetes.

- **[Slurm Workload Manager](https://github.com)**  
  Premier open-source, fault-tolerant, and highly scalable cluster management and job scheduling system powering the majority of the world's top HPC supercomputers and large-scale AI GPU clusters.

- **[Nomad (HashiCorp)](https://github.com)**  
  Simple, single-binary open-source workload orchestrator capable of scheduling containerized, non-containerized, GPU, and batch compute jobs across multi-region clusters.

- **[dstack](https://github.com)**  
  Open-source, lightweight container orchestrator tailored for AI workloads—unifying GPU provisioning, dev environments, distributed training, and inference across cloud providers and on-prem servers.

- **[Kubeflow Training Operator](https://github.com)**  
  Kubernetes-native operator for running distributed training and fine-tuning jobs across PyTorch (`PyTorchJob`), TensorFlow, MPI, XGBoost, and JAX workers.

- **[Dask Kubernetes (`dask/dask-kubernetes`)](https://github.com)**  
  Official open-source operator and cluster manager enabling native dynamic scaling of Dask worker pods on Kubernetes clusters.

- **[Apache Mesos & Apache YARN](https://github.com)**  
  Foundational open-source distributed cluster resource managers providing fine-grained CPU, memory, and disk isolation for multi-tenant big-data frameworks.

- **[CELERY & Dramatiq (Distributed Task Queues)](https://github.com)**  
  Battle-tested open-source distributed task queue ecosystems for Python enabling horizontally scalable background compute workers backed by Redis, RabbitMQ, or SQS.

- **[Temporal](https://github.com)**  
  Open-source durable execution platform orchestrating long-running, fault-tolerant distributed compute workflows, retries, and state recovery across worker fleets.

- **[Cluster Autoscaler (Kubernetes SIGs)](https://github.com)**  
  Standard open-source Kubernetes component that automatically adjusts the size of cloud node groups when pods fail to schedule due to insufficient resources or when nodes are underutilized.

### Additional Strong Open-Source Options

- **[HAMi (Heterogeneous AI Computing Virtualization Middleware)](https://github.com)** — Open-source all-in-one Kubernetes device plugin enabling fractional GPU sharing, vGPU memory isolation, and multi-vendor accelerator scheduling.
- **[NVIDIA GPU Operator](https://github.com)** — Open-source Kubernetes operator automating the deployment of GPU drivers, container runtimes, DCGM telemetry, and MIG partitioning across compute nodes.
- **[GPUStack](https://github.com)** — Open-source GPU cluster manager for running distributed AI models across heterogeneous GPU and CPU worker nodes with unified OpenAI-compatible APIs.
