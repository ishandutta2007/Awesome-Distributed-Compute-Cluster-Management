# Awesome-Distributed-Compute-Cluster-Management

## Top Distributed Compute Cluster Management Ecosystem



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
