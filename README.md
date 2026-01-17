# A-Secure-Sandbox-for-Pre-Clinical-Evaluation-of-LLM-in-Patient-Portal-Message-Management

### Risk-Aware Clinical Message Triage and Decision Support System with Pre-Clinical Evaluation Interface

Abstract
**Objective**: The growing use of artificial intelligence (AI) to support patient-portal message management requires rigorous pre-clinical evaluation. Directly testing AI inside electronic health record (EHR) systems can pose safety, workflow, and data-governance risks. We developed and described a secure user interface (UI) that enables clinical and technical teams to experiment with AI use cases for portal messaging on de-identified data before clinical integration.

**Materials and Methods**: We developed a web UI in the Python three programming environment with a modular backend for data handling, de-identification, and AI task execution. The system runs in a secure research environment equipped with an NVIDIA GRID T4-1Q GPU and institutional access controls. An IRB-approved corpus of patient-portal messages was cleaned to a dementia-relevant subset of 6,941 Medical Advice Request messages. A de-identification pipeline was designed to remove or replace personal health identifiers. The platform supports single-message and batch workflows and exposes exemplar LLM-enabled tasks such as authorship identification, message categorization, criticality flagging, and response drafting using zero-/one-/few-shot prompting. Only de-identified text is sent to the model endpoint.

<img width="935" height="357" alt="image" src="https://github.com/user-attachments/assets/e249b057-12d5-4d16-bf45-678e117f0fce" />


<img width="711" height="322" alt="image" src="https://github.com/user-attachments/assets/b8169490-46ee-4015-bcb7-2f38977ff179" />

**Results**: The system successfully executed end-to-end workflows: ingest de-identified messages, run individual or batch AI analyses, and present outputs for review. PHI masking was consistently applied across the corpus in our bench tests; exemplar runs showed that prompting strategies yield interpretable outputs for authorship identification, categorization, and criticality flagging, while response drafting produced editable clinician starting points. A token-based cost readout provided transparent operating estimates for LLM-backed tasks.

**Discussion**: This framework offers a practical path to study AI behavior on real, de-identified messages without touching live EHR workflows. It supports exploratory testing, prompt iteration, and comparative analyses, including LLM prompts versus baseline models, while preserving governance boundaries. We discuss design choices, safety controls, and limits of a sandbox approach.

**Conclusions**: A secure, UI-based sandbox enables health-system teams to evaluate AI use cases for patient-portal messaging before clinical integration. The goal is not to assume benefit but to generate evidence about feasibility, risks, and fit to clinical needs in a controlled setting.

#### Tech Stack
```
Language:
- Python 3.12

Frontend:
- Streamlit 1.46.1

Backend / ML:
- spaCy
- scispaCy
- scikit-learn
- Faker

Large Language Models:
- Azure OpenAI (GPT-4)
- OpenAI Python SDK

Data Handling:
- pandas
- numpy

Infrastructure:
- Secure research environment
- NVIDIA GRID T4-1Q GPU

Governance:
- IRB-approved clinical data
- De-identification pipeline
```
