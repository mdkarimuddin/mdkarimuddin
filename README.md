# Md Karim Uddin, PhD

I ship LLM and RAG applications with evaluation in CI, human-in-the-loop guardrails, and public demos — and I bring deep experience building ML systems on large biological datasets (DNA language models, metagenomics, multi-omics on HPC).

**PhD, University of Helsinki** (Faculty of Veterinary Medicine; dissertation: computational early-life gut microbiota) · **MEng Big Data Analytics** (Arcada) · Postdoctoral researcher, Vatanen Lab · Helsinki, Finland  
Open to data science, machine learning, and AI-engineer roles in Finland (English-language). Also open to the rest of the EU and Switzerland.

[LinkedIn](https://www.linkedin.com/in/md-karim-uddin-phd-aa87649a/) · [Email](mailto:karim.vetmed@gmail.com) · [Live RAG demo](https://eu-regulation-rag.onrender.com)

---

## Featured work

### LLM apps, RAG, and evaluation *(personal demos — live where linked)*
- **[eu-regulation-rag](https://github.com/mdkarimuddin/eu-regulation-rag)** — Cited Q&A over the EU AI Act and GDPR. [Live](https://eu-regulation-rag.onrender.com). Weekly CI smoke-eval hits the public `/ask` URL via [llm-eval-harness](https://github.com/mdkarimuddin/llm-eval-harness) (retrieval + answer gates).
- **[loan-agreement-rag](https://github.com/mdkarimuddin/loan-agreement-rag)** — Underwriter-assist demo on open synthetic loan docs: RAG with citations, then propose → human confirm → audit (never auto-approve). [Live](https://loan-agreement-rag.onrender.com). Not a lending product.
- **[llm-eval-harness](https://github.com/mdkarimuddin/llm-eval-harness)** — Score LLM/RAG answers in CI: means, bootstrap CIs, failing thresholds.
- **[mcp-analytics-agent](https://github.com/mdkarimuddin/mcp-analytics-agent)** — MCP tool-using agent on a synthetic multi-table DB: read-only SQL guardrails, PII column blocking, propose-then-human-approve changes, harness smoke in CI.
- **[llm-serving-bench-csc](https://github.com/mdkarimuddin/llm-serving-bench-csc)** — Serving benchmark harness for CSC Roihu (vLLM vs Hugging Face generate; GH200 Slurm scripts). GPU result tables after cluster runs.

### Microbial sequence classification
- **[triMGE-cpu](https://github.com/mdkarimuddin/triMGE-cpu)** — 5-mer SVM for phage, phage-plasmid, and plasmid sequences. The shipped model scores **91.9%** on 638 test sequences; a model fit on the training split only scores **91.4%** on the same sequences (leakage check). [Try the demo](https://trimge-cpu-wxkbzdebrh3nejpcjdhjum.streamlit.app/).
- **[hyenadna-phage-classification](https://github.com/mdkarimuddin/hyenadna-phage-classification)** — Full-length classification experiments with HyenaDNA on HPC.
- **[megadna-phage-classification](https://github.com/mdkarimuddin/megadna-phage-classification)** — Phage / plasmid / phage-plasmid experiments with a pre-trained megaDNA model (~97.73% AUC in project docs).

### Hybrid modelling and ML on HPC
- **[hybrid-modeling-bioprocess](https://github.com/mdkarimuddin/hybrid-modeling-bioprocess)** · **[real-data-hybrid-modeling](https://github.com/mdkarimuddin/real-data-hybrid-modeling)** — Mechanistic ODEs + LSTM (reported R² ≈ 0.99 on experimental data in project docs).
- **[hybrid-mlops-pipeline](https://github.com/mdkarimuddin/hybrid-mlops-pipeline)** — Train on HPC, track experiments, lean serving path.
- **[distributed-ml-training](https://github.com/mdkarimuddin/distributed-ml-training)** — Multi-GPU PyTorch patterns for cluster environments.

### Wearable / health time series *(demos — cite when the role is sensor/healthtech)*
- **[oura_readiness_prediction](https://github.com/mdkarimuddin/oura_readiness_prediction)** — LSTM + attention (reported R² ≈ 0.87).
- **[human_vital_signs](https://github.com/mdkarimuddin/human_vital_signs)** · **[multimodal-sleep-forecasting](https://github.com/mdkarimuddin/multimodal-sleep-forecasting)** · **[fitbit_sleep_analysis](https://github.com/mdkarimuddin/fitbit_sleep_analysis)**

---

## Current research (Vatanen Lab)

Horizontal gene transfer across **15** infant gut microbiome studies (**40,000+** bacterial genomes), with multi-study metagenomic integration and reproducible workflows on **CSC Roihu** (earlier Puhti).

---

## Stack

Python · FastAPI · RAG / hybrid retrieval · llm-eval-harness · Anthropic API · MCP · Docker / Apptainer · GitHub Actions CI · Render deploy · vLLM (bench harness) · PyTorch · scikit-learn · SQL · MLflow · Slurm on CSC **Roihu** (current) and Puhti · Microsoft Azure for AI and Machine Learning (Coursera, Jul 2025) · AWS (familiar)

Bioinformatics context: metagenomics, HGT / mobile-element analyses, large genome-scale datasets, FAIR practices.

---

## Background (short)

- Postdoctoral Researcher, University of Helsinki (Apr 2024 – present)
- Doctoral Researcher, University of Helsinki (Jan 2020 – Feb 2024)
- Earlier research roles at icddr,b and ECTAD-FAO (field epidemiology and data)
- 6 peer-reviewed publications · about 183 citations · PhD Thesis Award (Suomen Sianjalostussäätiö, 2024)

Finnish citizen · Finnish B1 · Based in Helsinki · Open to relocate within the EU and Switzerland

---

## Looking for

Data scientist / ML / AI engineer roles in Finland (English-language product and health-tech), plus computational biology / scientific-data bridge roles. Also open to EU / Switzerland / Norway.

If that matches a role on your team, reach out via LinkedIn or email.
