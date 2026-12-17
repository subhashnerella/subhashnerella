# Subhash Nerella, PhD

**Machine learning engineer and researcher building clinical AI, from model to bedside.**

Postdoctoral Associate at the Intelligent Health Lab, University of Florida. I work on large language models, time-series models and computer vision for the intensive care unit, and on the systems that run them in hospitals.

[![Website](https://img.shields.io/badge/Website-subhashnerella.com-0021A5?style=flat-square)](https://www.subhashnerella.com)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-722_citations-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=SH7bWKAAAAAJ&hl=en)
[![Email](https://img.shields.io/badge/Email-subhashnerella%40ufl.edu-555555?style=flat-square)](mailto:subhashnerella@ufl.edu)

---

### What I do

- **Clinical prediction.** LLMs and state-space models that predict ICU delirium, patient acuity and need for life-sustaining therapy from EHR data, trained on 100,000+ ICU stays.
- **Computer vision and sensing.** Facial action unit detection for pain, mobility and posture estimation from depth video, and diffusion models for synthetic patient images.
- **Production ML systems.** Bedside recording carts with on-device inference, data services and clinician dashboards deployed in a live ICU study (400+ patients, 100+ TB of multimodal data).

### Featured work

| Project | What it does | Stack |
|---|---|---|
| **I2CU-ADAPT intelligent ICU** | End-to-end platform: bedside capture carts with on-device AI, a fleet monitoring dashboard, a data service and clinician dashboards for acuity, delirium, pain and mobility. *Code private (clinical data).* | Python, PyTorch, FastAPI, MongoDB, Next.js, Docker, Jetson Orin |
| **APRICOT-M** | Real-time prediction of ICU patient acuity and therapy requirements with state-space models. *Nature Communications, 2025.* | PyTorch, Mamba |
| **DeLLiriuM** | LLM that predicts ICU delirium from structured EHR data across 195 hospitals. *Scientific Reports, 2025.* | PyTorch, Hugging Face, PEFT |
| **Facial action unit detection** | Swin-Transformer pain AU detection on ICU patients, deployed in real time with ONNX Runtime on edge GPUs. | PyTorch Lightning, ONNX Runtime, Jetson Orin |
| **MELON** | Multimodal mixture-of-experts for long-term mobility estimation from wearables. *MICCAI, 2025.* | PyTorch |
| [**Non-invasive glucose monitoring**](https://github.com/subhashnerella/NonInvasiveGlucoseMonitoring) | Glucose prediction from RF spectroscopy sensor data, reaching 11.7% MARD (below the 15% clinical threshold). | scikit-learn, PyTorch |

### Selected publications

- Transformers and large language models in healthcare: a review. *Artificial Intelligence in Medicine*, 2024. **390+ citations.**
- Real-time prediction of ICU patient acuity and therapy requirements using state-space modelling. *Nature Communications*, 2025.
- A large language model for delirium prediction in the ICU using structured electronic health records. *Scientific Reports*, 2025.
- MELON: multimodal mixture-of-experts with spectral-temporal fusion for long-term mobility estimation in critical care. *MICCAI*, 2025.

Full list on [Google Scholar](https://scholar.google.com/citations?user=SH7bWKAAAAAJ&hl=en): 38 papers, h-index 11.

### Tech stack

**ML and AI:** PyTorch, Lightning, Hugging Face Transformers, PEFT, TRL, scikit-learn, ONNX Runtime, OpenCV  
**Languages:** Python, TypeScript, C++, SQL, R  
**Systems:** FastAPI, React, Next.js, MongoDB, Redis, Docker, Linux, GCP, NVIDIA Jetson  
**MLOps:** Weights & Biases, Neptune, Git, distributed multi-GPU training

### Background

- **PhD, Biomedical Engineering**, University of Florida (2023). Dissertation on patient facial cue monitoring in an AI-augmented ICU.
- **Software Development Engineer**, Dassault Systèmes (2013–2016).
- **Instructor**, Medical Artificial Intelligence, University of Florida (Spring 2026). Reviewer for MICCAI, npj Digital Medicine and IEEE JBHI.
