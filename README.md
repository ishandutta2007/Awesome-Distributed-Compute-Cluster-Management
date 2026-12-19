<p align="center">
  <img src="assets/banner.svg" alt="Awesome Distributed Compute Cluster Management Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Distributed Compute Cluster Management

## 🌐 Top Distributed Compute Cluster Management Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Distributed AI/ML & Data Clusters, GPU & Batch Job Schedulers, Kubernetes Autoscalers, Spot Instance Orchestration & Serverless Compute Fabrics*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Distributed Compute Cluster Management**. These tools provision, auto-scale, bin-pack, and orchestrate distributed CPU and GPU compute clusters—enabling large-scale Apache Spark/Dask data processing, distributed Ray AI/ML training and inference, HPC batch scheduling, Spot/Preemptible node optimization, and multi-cloud compute brokering.



**Examples** include Databricks Cluster Management, Anyscale, Coiled, Cast AI, Spot by NetApp, Amazon EMR, Kubernetes (GKE/EKS), Modal, RunPod, and SkyPilot (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, distributed AI/data compute engines (Ray, Apache Spark, Dask), Kubernetes autoscalers and batch schedulers (Karpenter, Kueue, Volcano, KEDA), multi-cloud GPU orchestrators (SkyPilot, dstack), and HPC workload managers (Slurm) — ideal for ML infrastructure engineers, data platform teams, SREs, and HPC architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🐙 Open-Source GitHub Projects](#-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global **Cloud HPC & Distributed Compute** market is estimated at **$34.6B–$37B** in 2025–2026 (within a broader **$286B+** AI infrastructure market). Rather than a winner-take-all monopoly, the sector is **moderately to heavily fragmented** across hyperscale cloud oligopolies (AWS, GCP, Azure), specialized GPU neoclouds (RunPod, Modal), and diverse orchestration layers (Kubernetes, Ray, Slurm, Spark).

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Managed Kubernetes (Google GKE, Amazon EKS, Azure AKS)](https://google.com)** | Enterprise managed Kubernetes control planes offering node auto-provisioning, TPU/GPU slice scheduling, multi-cluster fleet management, and autoscaling compute tiers. | **$0.10/cluster/hr** (~$73/mo) for GKE, EKS, and AKS Standard; **$0/hr** for AKS Free Tier | **GKE:** $74.40/mo credit (covers 1 Zonal/Autopilot cluster). **AKS:** Forever-free control plane (no uptime SLA). **EKS:** No free control plane (billed from hour 1; 12-mo AWS Free Tier covers 750 hrs/mo `t2/t3.micro`). | **$128.7B+** AWS annual revenue; $2T–$3T+ parent market caps |
| **[Amazon EMR (Elastic MapReduce)](https://amazon.com)** | Managed cloud big-data platform for running distributed Apache Spark, Hive, Presto, Trino, and Flink clusters across EC2, EKS, and serverless compute environments. | **~$0.011/hr** EMR fee + EC2, or EMR Serverless from **$0.0526/vCPU-hr** + **$0.0058/GB-hr** | **No dedicated EMR free tier**; 12-month AWS Free Tier covers 750 hrs/mo EC2 `t2/t3.micro` & 5GB S3 for supporting resources. | **$128.7B** AWS annual revenue (2025) |
| **[Databricks Cluster Management & Serverless Compute](https://databricks.com)** | Managed unified analytics and AI compute platform offering auto-scaling all-purpose and job clusters, Photon vectorized execution, GPU pools, and instant serverless SQL/notebook compute. | **$0.07/DBU** (AI/Serving) & **$0.15/DBU** (Data Engineering Jobs) + cloud compute | **28-day Free Trial** with up to **$400** in credits; **Free Edition** forever free for personal/learning (capped at 5 concurrent jobs, 2X-Small SQL warehouse, daily quota). | **$236B** valuation ($8B+ revenue run-rate) |
| **[Modal](https://modal.com)** | Serverless cloud compute platform allowing Python developers to run distributed GPU workloads, parallel batch jobs, and inference endpoints in milliseconds via simple code decorators. | **$0/mo** Starter + per-second metered compute; Team from **$250/mo** + metered compute | **$30/month** in free compute credits forever on Starter plan (excludes per-token Model APIs). | **$15.75B** valuation (~$1B annualized revenue) |
| **[Spot by NetApp (Ocean & Elastigroup)](https://spot.io)** | CloudOps automation platform using predictive analytics to run containerized and stateful compute clusters reliably on discounted Spot and Preemptible cloud instances. | **% of cloud spend/savings** managed (custom enterprise); API/dev entry from **$0** | **Free API/prototyping tier** (10 req/min, 1,000 req/month); **30-day free trial** for select NetApp cloud services. | **$6.93B** annual revenue (NetApp) |
| **[Anyscale](https://anyscale.com)** | Managed cloud platform built by the creators of Ray for scaling distributed AI/ML training, fine-tuning, batch inference, and Ray Serve applications with automated cluster lifecycle and fault tolerance. | **Pay-as-you-go per instance-hour** (cloud compute + Anyscale platform metering) | **$100–$500** in introductory free trial credits for new users (no permanent free compute tier). | **$1.0B–$2.5B** valuation (~$100M–$300M est. ARR) |
| **[RunPod](https://runpod.io)** | Distributed GPU cloud platform providing on-demand and spot GPU pods, serverless autoscaling GPU endpoints, and custom container orchestration for AI training and inference. | **$0.16/hr** (RTX A5000 Community Cloud) / **$0.27/hr** (Secure Cloud); per-second billing | Up to **$25** introductory promotional credits for new accounts (no permanent free tier; $80/hr default spend cap). | **$1.0B** valuation ($240M–$325M+ ARR) |
| **[CAST AI](https://cast.ai)** | Autonomous Kubernetes automation and cost-optimization platform providing real-time node autoscaling, automated bin-packing, Spot instance fallback, and GPU workload optimization. | From **$200/mo** (entry monitoring) or **custom %** of cloud spend/savings managed | **Forever-free read-only tier** for Cost Monitoring, Cluster Analysis, and Savings Reports (no credit card required). | **$1.0B+** valuation (~$60M est. revenue) |
| **[SkyPilot (Hosted / Managed Control Plane & Multi-Cloud Broker)](https://skypilot.co)** | Multi-cloud AI and batch compute orchestration layer that automatically finds the cheapest available GPUs/CPUs across clouds, provisions clusters, and handles spot preemptions. | **$0** (Open-source CLI); **Custom/quote-based** for Commercial SkyPilot Platform | **Forever-free** Apache 2.0 open-source core with unlimited local/BYOC orchestration. | **$100M–$250M** est. valuation ($20M Seed) |
| **[Coiled](https://coiled.io)** | Cloud-hosted compute platform that spins up ephemeral, auto-scaling Dask and Python clusters in AWS, GCP, and Azure in seconds for large-scale tabular and scientific workloads. | **$100/mo** Basic (2 seats, $100 usage allowance) or **$0.05/CPU-hr**; Pro **$500/mo** (6 seats) | **Forever-free tier** with **$25/mo** usage (~500 CPU-hrs) in own cloud or **$10/mo** (~200 CPU-hrs) in Coiled cloud (1 seat, 1 workspace, no overages). | **Private** ($21M Series A; valuation/revenue undisclosed) |



## 🐙 Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Kubernetes (`kubernetes/kubernetes`)](https://github.com/kubernetes/kubernetes)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/kubernetes?style=social&color=white)](https://github.com/kubernetes/kubernetes/stargazers)  
  Industry-standard open-source container orchestration system for automating deployment, scaling, and management of distributed compute clusters.

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Industry-standard open-source unified analytics engine for large-scale distributed data processing, SQL, streaming, and ML across Kubernetes, YARN, and standalone clusters.

- **[Ray (`ray-project/ray`)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Flagship open-source unified compute framework for scaling Python and AI workloads—providing distributed actors, Ray Train, Ray Data, Ray Tune, and Ray Serve across multi-node CPU/GPU clusters.

- **[Celery (`celery/celery`)](https://github.com/celery/celery)** [![GitHub_Stars](https://img.shields.io/github/stars/celery/celery?style=social&color=white)](https://github.com/celery/celery/stargazers)  
  Battle-tested open-source distributed task queue ecosystem for Python enabling horizontally scalable background compute workers backed by Redis, RabbitMQ, or SQS.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Open-source framework and distributed processing engine for stateful computations over unbounded and bounded data streams.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Open-source durable execution platform orchestrating long-running, fault-tolerant distributed compute workflows, retries, and state recovery across worker fleets.

- **[Nomad (`hashicorp/nomad`)](https://github.com/hashicorp/nomad)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/nomad?style=social&color=white)](https://github.com/hashicorp/nomad/stargazers)  
  Simple, single-binary open-source workload orchestrator capable of scheduling containerized, non-containerized, GPU, and batch compute jobs across multi-region clusters.

- **[Apache Hadoop & YARN (`apache/hadoop`)](https://github.com/apache/hadoop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hadoop?style=social&color=white)](https://github.com/apache/hadoop/stargazers)  
  Foundational open-source distributed storage and cluster resource management framework (YARN) for large-scale big-data processing.

- **[Dask (`dask/dask`)](https://github.com/dask/dask)** [![GitHub_Stars](https://img.shields.io/github/stars/dask/dask?style=social&color=white)](https://github.com/dask/dask/stargazers)  
  Flexible open-source parallel computing library for Python that scales NumPy, pandas, and scikit-learn workflows from single laptops to thousand-node distributed clusters.

- **[SkyPilot (`skypilot-org/skypilot`)](https://github.com/skypilot-org/skypilot)** [![GitHub_Stars](https://img.shields.io/github/stars/skypilot-org/skypilot?style=social&color=white)](https://github.com/skypilot-org/skypilot/stargazers)  
  Open-source framework for running LLMs, AI, and batch jobs on any cloud or Kubernetes cluster—automatically provisioning instances, syncing data, and recovering from spot preemptions.

- **[KEDA (`kedacore/keda`)](https://github.com/kedacore/keda)** [![GitHub_Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers)  
  CNCF graduated open-source component enabling event-driven autoscaling (including scale-to-zero) for distributed worker clusters based on Kafka lag, SQS queues, Prometheus metrics, and GPU utilization.

- **[Cluster Autoscaler (`kubernetes/autoscaler`)](https://github.com/kubernetes/autoscaler)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/autoscaler?style=social&color=white)](https://github.com/kubernetes/autoscaler/stargazers)  
  Standard open-source Kubernetes component that automatically adjusts the size of cloud node groups when pods fail to schedule due to insufficient resources or when nodes are underutilized.

- **[Karpenter (`aws/karpenter-provider-aws`)](https://github.com/aws/karpenter-provider-aws)** [![GitHub_Stars](https://img.shields.io/github/stars/aws/karpenter-provider-aws?style=social&color=white)](https://github.com/aws/karpenter-provider-aws/stargazers)  
  High-performance open-source Kubernetes node autoscaler that dynamically provisions right-sized, just-in-time compute instances (including Spot and GPU nodes) based on unschedulable pod constraints.

- **[GPUStack (`gpustack/gpustack`)](https://github.com/gpustack/gpustack)** [![GitHub_Stars](https://img.shields.io/github/stars/gpustack/gpustack?style=social&color=white)](https://github.com/gpustack/gpustack/stargazers)  
  Open-source GPU cluster manager for running distributed AI models across heterogeneous GPU and CPU worker nodes with unified OpenAI-compatible APIs.

- **[Volcano (`volcano-sh/volcano`)](https://github.com/volcano-sh/volcano)** [![GitHub_Stars](https://img.shields.io/github/stars/volcano-sh/volcano?style=social&color=white)](https://github.com/volcano-sh/volcano/stargazers)  
  CNCF open-source batch system built on Kubernetes offering gang scheduling, fair-share queues, topology-aware GPU scheduling, and native integrations for Spark, Ray, PyTorch, and TensorFlow.

- **[HAMi (`Project-HAMi/HAMi`)](https://github.com/Project-HAMi/HAMi)** [![GitHub_Stars](https://img.shields.io/github/stars/Project-HAMi/HAMi?style=social&color=white)](https://github.com/Project-HAMi/HAMi/stargazers)  
  Open-source all-in-one Kubernetes device plugin enabling fractional GPU sharing, vGPU memory isolation, and multi-vendor accelerator scheduling.

- **[Slurm Workload Manager (`SchedMD/slurm`)](https://github.com/SchedMD/slurm)** [![GitHub_Stars](https://img.shields.io/github/stars/SchedMD/slurm?style=social&color=white)](https://github.com/SchedMD/slurm/stargazers)  
  Premier open-source, fault-tolerant, and highly scalable cluster management and job scheduling system powering the majority of the world's top HPC supercomputers and large-scale AI GPU clusters.

- **[Kueue (`kubernetes-sigs/kueue`)](https://github.com/kubernetes-sigs/kueue)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes-sigs/kueue?style=social&color=white)](https://github.com/kubernetes-sigs/kueue/stargazers)  
  Kubernetes-native job queueing and resource quota manager that controls when distributed batch, AI/ML, and HPC jobs are admitted, suspended, or preempted across shared clusters.

- **[Spark on Kubernetes Operator (`kubeflow/spark-operator`)](https://github.com/kubeflow/spark-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/spark-operator?style=social&color=white)](https://github.com/kubeflow/spark-operator/stargazers)  
  Kubernetes operator simplifying the declarative specification, submission, monitoring, and dynamic executor scaling of Apache Spark applications on Kubernetes.

- **[NVIDIA GPU Operator (`NVIDIA/gpu-operator`)](https://github.com/NVIDIA/gpu-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/gpu-operator?style=social&color=white)](https://github.com/NVIDIA/gpu-operator/stargazers)  
  Open-source Kubernetes operator automating the deployment of GPU drivers, container runtimes, DCGM telemetry, and MIG partitioning across compute nodes.

- **[KubeRay (`ray-project/kuberay`)](https://github.com/ray-project/kuberay)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/kuberay?style=social&color=white)](https://github.com/ray-project/kuberay/stargazers)  
  Official open-source Kubernetes operator for deploying and managing the full lifecycle of `RayCluster`, `RayJob`, and `RayService` resources with autoscaling and fault tolerance.

- **[dstack (`dstackai/dstack`)](https://github.com/dstackai/dstack)** [![GitHub_Stars](https://img.shields.io/github/stars/dstackai/dstack?style=social&color=white)](https://github.com/dstackai/dstack/stargazers)  
  Open-source, lightweight container orchestrator tailored for AI workloads—unifying GPU provisioning, dev environments, distributed training, and inference across cloud providers and on-prem servers.

- **[Kubeflow Training Operator (`kubeflow/training-operator`)](https://github.com/kubeflow/training-operator)** [![GitHub_Stars](https://img.shields.io/github/stars/kubeflow/training-operator?style=social&color=white)](https://github.com/kubeflow/training-operator/stargazers)  
  Kubernetes-native operator for running distributed training and fine-tuning jobs across PyTorch (`PyTorchJob`), TensorFlow, MPI, XGBoost, and JAX workers.

- **[Apache YuniKorn (`apache/yunikorn-core`)](https://github.com/apache/yunikorn-core)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/yunikorn-core?style=social&color=white)](https://github.com/apache/yunikorn-core/stargazers)  
  Lightweight, universal open-source resource scheduler for Kubernetes and big-data workloads providing hierarchical queues, resource fairness, and high-throughput pod scheduling.

- **[Dask Kubernetes (`dask/dask-kubernetes`)](https://github.com/dask/dask-kubernetes)** [![GitHub_Stars](https://img.shields.io/github/stars/dask/dask-kubernetes?style=social&color=white)](https://github.com/dask/dask-kubernetes/stargazers)  
  Official open-source operator and cluster manager enabling native dynamic scaling of Dask worker pods on Kubernetes clusters.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Distributed-Compute-Cluster-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Distributed-Compute-Cluster-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Distributed Compute Cluster Management**! If you find this curated list helpful, please consider **starring** ⭐, **forking** 🍴, and **sharing** it with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007) ☕
