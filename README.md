<div align="center">
<img src="https://avatars.githubusercontent.com/u/149842059?v=4" width="120" style="border-radius: 50%"/>

  ## Ranim Rtimi
 
**Final-year Software Engineering Student · ISSAT Sousse, Tunisia**
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ranim_Rtimi-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/ranim-rtimi-663237300)
[![Email](https://img.shields.io/badge/Email-rtimiranim80@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rtimiranim80@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ranim85-181717?style=flat-square&logo=github)](https://github.com/ranim85)
 
</div>

 
## About me
 
I'm a third-year (final-year) Software Engineering student at ISSAT Sousse, with two internships behind me and a background spanning full-stack web development, backend architecture, and applied AI. Most of my projects have been practical by nature — real systems with real constraints, not just exercises.
 
Lately I've been focused on **AI that plugs into real engineering workflows**: deep-learning models that flag risky commits and anomalous logs, served through a CLI, a REST API and a CI bot that reviews pull requests. I'm also drawn to applied ML in healthcare, search engines over messy real-world data, and constraint-based optimization.
 
---
 
##  Featured Projects
 
### [ChangeGuard — AI Assistant for Software Change Review](https://github.com/ranim85/ChangeGuard)
> PyTorch (GRU · BiGRU · LSTM · Attention) · scikit-learn · FastAPI · Gradio · Docker · GitHub Actions · pytest
 
AI assistant that reviews software changes and detects anomalies in deliveries. A **BiGRU + attention** model predicts bug-inducing commits from the commit message, the project's last 8 changes and 14 code metrics — **AUC 0.888, F1 0.614, MCC 0.518** on 30,111 unseen commits (chronological split, +19% MCC vs. Random Forest), catching **61% of faulty commits by reviewing only 20% of changed lines**. An unsupervised GRU detects log anomalies on 570k HDFS sessions (99.4% recall, 0.63% false alarms). Shipped as a CLI for any git repo, a REST API, a Gradio demo, a Docker image and a **GitHub Actions bot that comments on every pull request** (23 automated tests).
 
---
 
### [NutriSearch — Multilingual Food-Product Search on Elasticsearch](https://github.com/ranim85/nutrisearch-elasticsearch)
> Elasticsearch 8 · Kibana · Python · FastAPI · Docker Compose · pytest · GitHub Actions
 
Multilingual food-product search & analytics on real Open Food Facts data (~4M products). Streaming ingestion into a **3-node Elasticsearch cluster** (100k products indexed, 0 failures), data-quality controls (171k invalid rows filtered, allergens normalised from 6 languages to the 14 EU allergens: coverage 1.3% → 35.7%). Search in 4 languages with typo tolerance, autocomplete, 7 facets, allergen exclusion and healthier alternatives; real-time analytics, zero-downtime reloads via alias swap, 42 unit tests + CI.
 
---
 
### [Diabetes 30-Day Readmission Prediction](https://github.com/ranim85/diabetes-readmission-prediction)
> Python · pandas · scikit-learn · imbalanced-learn · SHAP · SciPy · Jupyter
 
End-to-end ML pipeline on 101,766 hospital encounters (130 US hospitals), deduplicated to 69,987 patients with **no patient-level leakage**. 8 classifiers compared, tuned gradient boosting (ROC-AUC 0.65, PR-AUC 0.18 = 2× chance), calibrated probabilities (Brier 0.079), SHAP explanations, **fairness audit**, decision curve analysis and a model card. Plus length-of-stay regression and K-Means patient segmentation. *Team project.*
 
---
 
### [Polyp Segmentation in Colonoscopy](https://github.com/ranim85/polyp-seg)
> PyTorch · segmentation-models-pytorch · SegFormer (Hugging Face) · ONNX Runtime · Gradio · OpenCV · Albumentations
 
U-Net, U-Net++ and SegFormer-B2 compared on Kvasir-SEG — **Dice 0.912, IoU 0.855** on the test set — and stress-tested on 1,188 images from 3 external datasets, where SegFormer cuts the average Dice drop by 38%. Real-time inference (105 FPS U-Net / 58 FPS SegFormer on a T4), verified ONNX export, and a Gradio demo for images and video. *Pair project.*
 
---
 
### [EduQuest Island — 3D Educational Game with an Adaptive Learning Engine]([LIEN_DU_DEPOT](https://github.com/ranim85/EduQuest))
> C# 14 · .NET 10 · ASP.NET Core · Blazor WebAssembly · EF Core · PostgreSQL · SignalR · Three.js · OpenTelemetry · xUnit · Stryker.NET · Docker

Full-stack .NET game where children aged 6–10 explore a procedural 3D island and solve challenges in maths, reading, logic and science (French, English, Arabic with right-to-left). Underneath, a **learning engine** tracks **33 skills** with Elo-based mastery and Leitner spaced repetition, and adapts difficulty per subject; grading and rewards are server-side. An optional **LLM hint companion** sits behind a port, a safety policy and an offline fallback, so it can never block the game or reveal an answer. Clean Architecture in 6 projects with 11 ADRs, **181 automated tests** including executable architecture rules and mutation testing, OpenTelemetry with the Aspire dashboard, GDPR export and erasure. Parent, teacher and admin areas with JWT roles and live SignalR feeds. *Pair project.*
 
---
 
### [Healthcare ML System — Diabetes Risk Prediction](https://github.com/ranim85/healthcare_project)
> XGBoost · FastAPI · Streamlit · MLflow · SHAP · Docker · Optuna · Pytest
 
Production-grade ML system for clinical risk modeling. Calibrated XGBoost pipeline with Optuna hyperparameter search, FastAPI serving with strict Pydantic validation, SHAP explainability, MLflow experiment tracking, and 15 automated tests covering leakage, corruption, and inference paths. ROC-AUC: 0.7768 · F1: 0.8014 · Recall: 0.8692.
 
---
 
### [PFE Management & Defense Scheduling Platform](https://github.com/ranim85/PFE_Management_-_Scheduling_Platform)
> React 18 · TypeScript · Spring Boot · OR-Tools CP-SAT · Python · Docker
 
Intelligent platform automating defense scheduling across supervisors, rooms, and time slots. Formulated as a **constraint optimization model** from scratch using OR-Tools CP-SAT. The real challenge: encoding informal real-world constraints into a formal model without losing what made them meaningful.
 
---
 
### [Elderly Assistance Platform](https://github.com/ranim85/Elderly-Assistance-Platform)
> Angular 17 · Spring Boot · Spring Security · JWT · Docker · GitHub Actions
 
Full-stack platform coordinating elderly users, caregivers, and families. Four-role RBAC, Docker deployment with CI/CD pipeline, Clean Architecture throughout. **Internship deliverable at Bee Coders** — reviewed in a professional environment.
 
---
 
<details>
<summary><b>More projects</b></summary>
- **[E-learning Platform](https://github.com/ranim85/springboot-e-learning-platform)** — Spring Boot microservices · RabbitMQ · Eureka · Docker. Async messaging and service discovery, fully Dockerized.
- **[Event Reservation Platform](https://github.com/ranim85/MiniProjet2A-EventReservation-Symfony-RanimRtimi)** — Symfony 6 · JWT · WebAuthn · Docker. Secure event management with an admin dashboard and WebAuthn authentication.
</details>
---
 
##  Tech Stack
 
**Languages**
`Python` `Java` `C#` `JavaScript (ES6+)` `TypeScript` `C` `C++`
 
**AI & Deep Learning**
`PyTorch` `GRU / LSTM / Attention` `Hugging Face (SegFormer)` `Scikit-learn` `imbalanced-learn` `SHAP` `XGBoost` `ONNX Runtime` `Gradio` `MLflow`
 
**Data & Search**
`Pandas` `NumPy` `SciPy` `Elasticsearch 8` `Kibana` `Streaming ETL` `Matplotlib` `Seaborn`
 
**Backend & APIs**
`FastAPI` `Spring Boot` `ASP.NET Core (.NET 10)` `NestJS` `REST APIs` `SignalR` `Spring Security` `JWT`
 
**Frontend**
`Angular 17/18` `React 18` `Next.js` `Blazor WebAssembly` `Three.js`
 
**Architecture**
`Microservices` `Clean Architecture` `DDD` `RabbitMQ` `BullMQ` `Eureka`
 
**Optimization**
`OR-Tools (CP-SAT)` `Constraint Modeling` `Combinatorial Optimization`
 
**Databases**
`PostgreSQL (pgvector)` `MySQL` `Oracle` `Redis`
 
**DevOps & Tools**
`Docker` `Docker Compose` `Git/GitHub` `GitHub Actions (CI/CD)` `pytest` `xUnit` `Stryker.NET` `OpenTelemetry` `Ruff` `Linux` `Power BI`
 
---
 
##  Experience
 
**Software Engineer Intern — [Qartis Technologies](https://qartistech.tn/)** · July–August 2026 · Gabès, Tunisia
 
Built MediaHub, a full-stack Digital Asset Management platform and AI-powered media marketplace: async media pipelines (NestJS, Redis/BullMQ, MinIO), a FastAPI/ONNX AI service for captioning and summarization, hybrid semantic search with PostgreSQL/pgvector and multilingual embeddings, and Stripe Checkout. Clean Architecture/DDD, RBAC, GitHub Actions CI.
 
**Software Engineer Intern — [Bee Coders](https://www.beecoders.tn)** · July–August 2025 · Ariana, Tunisia
 
Built backend and frontend for an elderly assistance web platform in a professional team environment. Spring Boot APIs with Spring Security and JWT, four-role RBAC, Angular 17 frontend with Angular Material, Docker deployment with GitHub Actions CI/CD.
 
---
 
##  Certifications
 
- CCNA: Introduction to Networks — **Cisco**
- CCNA: Switching, Routing and Wireless Essentials — **Cisco**
- Python & AI / Machine Learning — **CodeQuest**
- Fundamentals of Industry 4.0 — **Novation City**
- Power BI — **Orange Digital Center**
---
 
##  Activities
 
- Google Developer Groups On Campus — Member *(2023–Present)*
- ISSATSO Club — HR Manager *(2025–Present)*
- Microsoft Club ISSATSO — Tech & Business Member *(2023–2025)*
---
 
##  Languages
 
`Arabic` Native · `French` C1 · `English` B2 · `German` A2.1
 
---
 
<div align="center">
*Building systems that work in the real world — not just on paper.*
 
</div>
