<div align="center">
  <img src="./panda-spinning.gif" width="140" alt="Spinning panda" />

  <h1>Hi, I'm David Katz 👋</h1>

  <p>
    <strong>Machine Learning Engineer</strong><br />
    LLM Post-Training · Model Evaluation · Inference
  </p>

  <p>
    <a href="https://www.linkedin.com/in/d-katz/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2" alt="LinkedIn" /></a>
    <a href="https://dkatz.ca/"><img src="https://img.shields.io/badge/Portfolio-38658A" alt="Portfolio" /></a>
    <a href="https://dkatz.ca/xray-crystal-centering-ai/"><img src="https://img.shields.io/badge/Research-14756F" alt="Thesis research" /></a>
    <a href="https://dkatz.ca/David_Katz_Resume.pdf"><img src="https://img.shields.io/badge/Resume-58657A" alt="Resume (PDF)" /></a>
  </p>
</div>

I'm a machine learning engineer with five years of software development experience. At UT Austin, I research language-model control of simulated scientific instruments. I've also built a multi-agent system for data governance at BMO Capital Markets and deployed computer vision models to 500+ NVIDIA Jetson devices at AI Spectral.

## Research

### [Small Language Models for X-Ray Peak Centering](https://dkatz.ca/xray-crystal-centering-ai/)

For my M.S. thesis in Computer Science at UT Austin, I built a perception pipeline with NumPy and SciPy to detect and track diffraction peaks in a simulated X-ray diffractometer.

I generated 13,614 synthetic observation-action pairs to teach Google's Gemma 4 E4B to control two motors. I used PyTorch and LoRA to post-train the model with supervised fine-tuning (SFT) followed by reinforcement fine-tuning (RFT). Across 940 clean development cases, the share of peaks centered within 20 steps rose from 3.9% zero-shot to 95.4% after SFT.

I then introduced a third motor without retraining the model. With updated instructions and calibration, Gemma centered the diffraction spot in **1,657 of 1,792 trials (92.47%)**. It used all three motors in 1,586 successful trials.

- [Best Poster, TACCSTER 2026](https://tacc.utexas.edu/news/latest-news/2026/10/28/texas-researchers-converge-at-tacc-for-record-setting-symposium/)
- [First-author research poster](https://doi.org/10.26153/tsw/65054)
- [TACCSTER lightning talk](https://doi.org/10.26153/tsw/66875)
- [Invited presentation at the Toronto Physical AI Workshop](https://www.youtube.com/watch?v=Zro-YPtpQJM), hosted by Nebius and Voxel51
- [APS Global Physics Summit 2027](https://summit.aps.org/smt/2027/events/SMT-F70/5) | Scheduled to chair a machine learning session, give an oral presentation and present a poster in April 2027.

At UT Austin's [GAMMA Lab](https://zhantaochen.github.io/gamma-ut-austin/), I also research world models for digital twins and contribute to platform security for [READINESS](https://news.rice.edu/news/2026/accelerating-discovery-rice-receives-nearly-20m-nsf-award-ai-powered-materials-laboratory), an NSF-funded materials science initiative led by Rice University.

## Selected Engineering Work

- **BMO Capital Markets** – Built 14 AI agents for data governance, with LangGraph for routing and retrieval-augmented generation (RAG) for bank policy lookups. Tuned vLLM for higher inference throughput, migrated APIs to FastAPI, and used Redis for job queues and caching.
- **AI Spectral** – Preprocessed multispectral eye images for clinical studies and helped set up Azure ML infrastructure for distributed training with PyTorch Lightning. Deployed offline semantic segmentation inference and over-the-air (OTA) updates to 500+ NVIDIA Jetson Orin Nano devices.
- **CIBC** – Built the production RAG pipeline for [CIBC AI](https://www.cibc.com/en/about-cibc/future-banking/ai/leadership/enterprise-generative-ai.html) using Azure AI Search. Developed an LLM evaluation harness to measure answer faithfulness with RAGAS. Scaled FastAPI services by running independent calls concurrently and caching user lookups.

## Technical Focus

- **Model training and evaluation** – Python, NumPy, SciPy, PyTorch, PyTorch Lightning, Hugging Face Transformers, PEFT/LoRA, SFT, RFT, reinforcement learning, RAGAS
- **Inference and ML systems** – vLLM, NVIDIA Jetson, OpenCV, Cython, Slurm, distributed training on Azure ML, experiment tracking with MLflow
- **LLM applications** – RAG, LangGraph, Langfuse, MCP, Azure AI Search, Azure OpenAI
- **Backend and infrastructure** – FastAPI, SQL, PostgreSQL, Redis, Docker, Kubernetes, Terraform, AWS, Azure, GCP

## Get in Touch

I'm open to full-time machine learning engineering opportunities in the United States starting in early 2027, particularly in model evaluation, inference, ML systems and LLM post-training.

I'm available for conversations with engineering teams and recruiters and open to remote work, hybrid opportunities and relocation.

Reach me on [LinkedIn](https://www.linkedin.com/in/d-katz/) or through [my portfolio](https://dkatz.ca/#contact).
