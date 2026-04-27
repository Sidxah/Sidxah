<div align="center">

## Sid Ahmed Bouamama

**M1 in Quantum & Distributed Computer Science · Université Paris-Saclay**

**Vision-Language Models · Self-Supervised Learning · Quantum ML**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sid-ahmed-bouamama/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sidahmedbouamama@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=github&logoColor=white)](https://sidxah.github.io)

</div>

---

### About

I am a research intern at [CEA LIST](https://list.cea.fr/) (LASTI Lab), supervised by [Prof. Adrian Popescu](https://adrianpopescu.github.io/), and an AI Research Engineer at [PyxiScience](https://pyxiscience.com) (Station F · StartX). I am applying to **M2 / Master's programmes in AI for September 2026**, then a PhD.

My work sits at the intersection of three areas I think will define the next decade of AI research:

- **Self-supervised representation learning and world models** — the JEPA paradigm ([V-JEPA](https://arxiv.org/abs/2404.08471), [V-JEPA 2](https://arxiv.org/abs/2502.04489)), masked and contrastive vision-language models ([CLIP](https://arxiv.org/abs/2103.00020), DINO, MAE, I-JEPA).
- **Quantum computing and Quantum Machine Learning** — variational algorithms (VQE, QAOA), quantum error correction, photonic [Quantum Reservoir Computing](https://arxiv.org/abs/2505.13933).
- **High-performance and distributed systems** — MPI, OpenMP, distributed algorithms, advanced C++ — as the substrate that makes large-scale, world-model-class learning possible.

The unifying question: *what computational primitives do we need to build systems that genuinely model their environment, rather than memorise patterns of it?*

---

### Currently

- **Research intern, [CEA LIST](https://list.cea.fr/) (LASTI Lab)** *(Jan 2026 – Present)* — TER on fine-grained text supervision in CLIP-like models, with PhD candidate Mehdi Zakaria Adjal. Manuscript in preparation.
- **AI Research Engineer, [PyxiScience](https://pyxiscience.com)** *(Aug 2025 – Present)* — under Jacques Lévy Véhel (former INRIA Research Director). Built the parallel async LLM-driven exercise-generation pipeline (with AST-based hallucination detection) that powers an adaptive learning platform serving 50k+ students at Sorbonne Paris Nord, NYU Paris and others. Incubated at **Station F (Paris)** and **StartX (Stanford)**.
- **Self-directed**: re-implementing CLIP from scratch, a from-scratch reproduction study of DDPMs on CIFAR-10, and reading systematically through the JEPA / world-model literature.

---

### Featured work

<table>
<tr>
<td width="50%" valign="top">

#### [CLIP from Scratch](https://github.com/Sidxah/CLIP-from-scratch)

Full PyTorch reimplementation of [Radford et al. (2021)](https://arxiv.org/abs/2103.00020), built as a baseline for my TER.

- Modified-ResNet vision encoder, from scratch
- Causal-Transformer text encoder with byte-pair tokenisation
- Symmetric InfoNCE loss with learnable temperature
- Trained on Flickr30k, **76.2 % zero-shot on CIFAR-10**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</td>
<td width="50%" valign="top">

#### [EPFL Quantum Hackathon 2026](https://github.com/Sidxah/EPFL-Quantum-Hackathon-2026)

*2nd place, Quandela Swaptions Challenge.* Predicting implied volatility surfaces with classical and quantum ML.

- PCA + LSTM pipeline recovering the Litterman–Scheinkman Level / Slope / Curvature modes
- Photonic **Quantum Reservoir Computing** circuit in [Perceval](https://perceval.quandela.net/) and [MerLin](https://merlin.quandela.net/)
- Beat the persistence baseline in real volatility units

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Qiskit](https://img.shields.io/badge/Quandela-3F2DCD?style=flat-square&logoColor=white)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### TER · CEA LIST (LASTI Lab)

Fine-grained text supervision in CLIP-like models, supervised by [Prof. Adrian Popescu](https://adrianpopescu.github.io/) with PhD candidate Mehdi Zakaria Adjal.

- Does fine-grained supervision change the *geometry* of the embedding space, or only top-of-training alignment?
- Does it improve few-shot transfer in low-data regimes?
- Does it generalise to natural language at inference?

Manuscript in preparation.

</td>
<td width="50%" valign="top">

#### [Hi! Paris Hackathon 2025](https://github.com/Sidxah/HiParis-Hackathon-2025)

*Top 3 of 400+ teams* (Polytechnique × HEC), PISA Education Innovation Challenge.

- Stacked ensemble (LightGBM + XGBoost + CatBoost), Optuna-tuned, **R² ≈ 0.77** on 1.7M PISA records
- Adversarial validation, K-Means cluster modelling, neural error correction, SHAP analysis
- Team of six across Paris-Saclay, Télécom SudParis, ENSEEIHT, ENSTA Paris

</td>
</tr>
</table>

Other repos: **[M1 NLP — LIAR2 fake-news detection](https://github.com/Sidxah/M1-NLP-LIAR2-FakeNews-Detection)** · **[M1 HPC — parallel computing](https://github.com/Sidxah/M1-HPC-Parallel-Computing)**.

DDPM reproduction study (M1 Deep Learning, Prof. Thomas Gerald, LISN / CNRS) — compact 8.93M-parameter U-Net, T-ablation showing FID saturation around T=500, and a negative result on deterministic DDIM in the compute-constrained regime. ICLR-style report and code under final review before release.

---

### Selected highlights

| | |
|---|---|
| **2nd place** | EPFL Quantum Hackathon 2026 — Quandela Swaptions Challenge (Lausanne) |
| **Top 3 of 400+** | Hi! Paris Hackathon 2025 — PISA Education Challenge (Polytechnique × HEC) |
| **AI Research Engineer** | PyxiScience (Station F · StartX) — under Jacques Lévy Véhel, former INRIA Research Director |
| **Open-source** | [Qiskit](https://qiskit.org/) ecosystem (IBM Quantum), 2025 – Present |

---

### Tech stack

<div align="center">

**Deep Learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

**Quantum**

![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=for-the-badge&logo=qiskit&logoColor=white)
![IBM Quantum](https://img.shields.io/badge/IBM_Quantum-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Quandela](https://img.shields.io/badge/Perceval_·_MerLin-3F2DCD?style=for-the-badge&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![OCaml](https://img.shields.io/badge/OCaml-EC6813?style=for-the-badge&logo=ocaml&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**HPC & Tools**

![MPI](https://img.shields.io/badge/MPI-005571?style=for-the-badge&logoColor=white)
![OpenMP](https://img.shields.io/badge/OpenMP-0066B3?style=for-the-badge&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

</div>

Currently learning: CUDA, distributed PyTorch training, 3D computer vision (NeRFs, Gaussian Splatting), diffusion models.

---

### GitHub stats

<div align="center">

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Sidxah&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Sidxah&layout=compact&theme=tokyonight&hide_border=true&langs_count=8)

</div>

---

### M2 Applications, September 2026

I am applying to **M2 and Master's programmes in AI** for **September 2026**, with a strong preference for research-oriented tracks in computer vision, self-supervised learning, world models, and quantum machine learning, then a PhD. If our research interests overlap, reach out by [email](mailto:sidahmedbouamama@gmail.com) or [LinkedIn](https://www.linkedin.com/in/sid-ahmed-bouamama/).
