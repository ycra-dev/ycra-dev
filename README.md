<h1 align="center">Hi, I'm Youngcheor Ra 👋</h1>
<p align="center"><em>Creating value from data — 데이터에서 가치를 만드는 사람</em></p>

<p align="center">
  <a href="https://ycra-dev.github.io"><img src="https://img.shields.io/badge/Blog-2563eb?style=flat-square&logo=rss&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/youngcheor-ra"><img src="https://img.shields.io/badge/LinkedIn-youngcheor--ra-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ycra.dev@gmail.com"><img src="https://img.shields.io/badge/Email-ycra.dev@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

---

**Platform & AI Engineer @ SK Telecom.** I turn data into value — building the **platforms** that let people work with their data effortlessly, and the **LLM-powered agents** that act on that data for them. Whether it's a self-service cluster platform or a domain-expert AI agent, the goal is the same: **shorten the distance between people and the value hidden in their data.**

### 🔭 Currently
Building a **multi-tenant, self-service data platform** that auto-provisions per-user **Spark / StarRocks** clusters on Kubernetes — operating **thousands of clusters** (hundreds concurrent). Working across the core orchestration service, the K8s operator, the API, observability, and CI/CD.

### ✍️ Writing
- **[StarRocks Operator는 왜 클러스터가 많아지면 멈추는가](https://ycra-dev.github.io/blog/starrocks-operator-scaling/)** — why the operator hangs at scale, and the tuning options I proposed upstream
- **[Kubernetes Informer를 쓸 때 주의할 점](https://ycra-dev.github.io/blog/informer-pitfalls/)** — event loss, cache consistency, and resync pitfalls
- **[Kubernetes Informer는 어떻게 동작하는가](https://ycra-dev.github.io/blog/kubernetes-informer/)** — Reflector, DeltaFIFO, and Indexer internals
- 📖 **[지능이동 (Intelligence Shift)](https://wikidocs.net/book/22330)** — a book in progress on how AI is reshaping society, serialized on WikiDocs

### 🔧 Open Source Contributions
**[StarRocks](https://github.com/StarRocks/starrocks)** — Iceberg REST catalog & FE fixes in the Java frontend, all with unit tests:
- Fixed an **NPE on `ALTER TABLE ... RENAME`** against Iceberg REST catalogs. **Merged into `main`** · [#76498 (merged)](https://github.com/StarRocks/starrocks/pull/76498)
- Fixed **`CREATE TABLE IF NOT EXISTS`** being ignored on Iceberg REST catalogs. **Merged into `branch-3.5`** · [#76308 (merged)](https://github.com/StarRocks/starrocks/pull/76308); main-branch PR in review · [#76307](https://github.com/StarRocks/starrocks/pull/76307)
- Fixed **`CREATE DATABASE IF NOT EXISTS`** being ignored on Iceberg REST catalogs by translating Iceberg-level exceptions in the FE connector. **Merged into `branch-3.5`** (shipped in 3.5.20) · [#75019 (merged)](https://github.com/StarRocks/starrocks/pull/75019); main-branch PR in review · [#75017](https://github.com/StarRocks/starrocks/pull/75017)
- Fixed **Finished Queries CSV export** — proper escaping and full-statement output in the FE web UI · [#76478](https://github.com/StarRocks/starrocks/pull/76478) *(in review)*

**[StarRocks K8s Operator](https://github.com/StarRocks/starrocks-kubernetes-operator)**
- Exposed hardcoded controller-runtime manager options (SyncPeriod, MaxConcurrentReconciles, QPS/Burst) as operational flags / Helm values for large-scale tuning · [#769](https://github.com/StarRocks/starrocks-kubernetes-operator/pull/769) *(open)* · [write-up](https://ycra-dev.github.io/blog/starrocks-operator-scaling/)

### 🧩 What I've worked on
| Area | Highlights |
| --- | --- |
| **K8s Platform & Operators** | Per-user Spark/StarRocks cluster orchestration · SharedIndexInformer-based controllers · multi-tenant performance tuning · idle-cluster Auto-Stop for cost optimization |
| **LLM / AI Agents** | Multi-step AI agent for the semiconductor-manufacturing domain (cut troubleshooting from hours to ~1 min) · stage-level agent evaluation · vLLM serving of Llama / Qwen / GPT-OSS |
| **RAG Systems** | HR chatbot with semantic, sentence-relevance chunking · SFT/DPO fine-tuning · self-hosted LLM-as-a-judge evaluation |
| **Observability** | Prometheus / Grafana / Thanos monitoring · annotation-based metric auto-instrumentation · custom alerting pipelines |

### 🛠️ Tech I use
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![StarRocks](https://img.shields.io/badge/StarRocks-00B0FF?style=flat-square)
![Java](https://img.shields.io/badge/Java_17-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
<br>
![vLLM](https://img.shields.io/badge/vLLM-FF6F61?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-8E44AD?style=flat-square)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)

### 🎤 Talks
- **Building Domain-Expert Agents** — AICO Seoul (AI Community Conference), Microsoft Korea · Nov 2025
- **Online Aggregation in Trino** — Trino KR Meetup #2, SKT Enterprise · Sep 2023

### 📫 Find me
- 🌐 Blog — [ycra-dev.github.io](https://ycra-dev.github.io)
- 💼 LinkedIn — [in/youngcheor-ra](https://www.linkedin.com/in/youngcheor-ra)
- 📧 Email — ycra.dev@gmail.com
