# 🌍 AQI Forecast — End-to-End MLOps Project

An end-to-end Machine Learning and MLOps project focused on forecasting Air Quality Index (AQI) through data engineering, model development, experiment tracking, pipeline automation, deployment, and monitoring.

## 🎯 Project Overview

**AQI Forecast** is a hands-on project developed to explore and learn the complete Machine Learning Operations (MLOps) lifecycle.

The goal is to build a reproducible and scalable machine learning system that can forecast air quality using historical environmental data and demonstrate how ML models can be managed and deployed in real-world applications.

Rather than focusing only on model accuracy, this project emphasizes the engineering practices required to take a machine learning model from experimentation to production.

## 🎓 Learning Objectives

- Understand the end-to-end MLOps lifecycle.
- Build reproducible machine learning pipelines.
- Perform data collection, validation, and preprocessing.
- Develop and evaluate forecasting models.
- Track experiments and model performance.
- Implement dataset and model versioning.
- Containerize ML applications.
- Automate testing and deployment.
- Deploy models through APIs.
- Monitor model performance and data drift.

## 🏗️ Project Structure

```text
aqi-forecast/
│
├── artifacts/       # Generated models, datasets and artifacts
├── configs/         # Project and model configurations
├── docs/            # Documentation and architecture
├── scripts/         # Automation and utility scripts
├── src/             # Core source code
├── tests/           # Unit and integration tests
│
├── .env.example     # Environment variable template
├── .gitignore
├── .pre-commit-config.yaml
├── .python-version
├── Phase_Completion.md
├── docker-compose.yml
├── pyproject.toml
└── uv.lock
```

## ⚙️ MLOps Roadmap

The project is being developed incrementally through the following phases.

| Phase | Focus | Status |
|---|---|---|
| 01 | Project setup and architecture | In Progress |
| 02 | Data collection and validation | Planned |
| 03 | Data preprocessing and feature engineering | Planned |
| 04 | Model development and evaluation | Planned |
| 05 | Experiment tracking with MLflow | Planned |
| 06 | Data and model versioning with DVC | Planned |
| 07 | ML pipeline automation | Planned |
| 08 | API development with FastAPI | Planned |
| 09 | Docker containerization | Planned |
| 10 | CI/CD with GitHub Actions | Planned |
| 11 | Model monitoring and drift detection | Planned |
| 12 | Production deployment | Planned |

*Project status will be updated as individual phases are completed.*

## 🛠️ Technology Stack

The following technologies are planned for exploring different parts of the MLOps lifecycle.

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Package Management | uv |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Experiment Tracking | MLflow |
| Data Versioning | DVC |
| API Development | FastAPI |
| Containerization | Docker |
| Orchestration | Prefect |
| CI/CD | GitHub Actions |
| Testing | Pytest |
| Monitoring | Evidently AI |

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- Git
- uv
- Docker (for containerized components)

### 1. Clone the repository

```bash
git clone https://github.com/rajputsudhanshu027/aqi-forecast.git

cd aqi-forecast
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

Configure the required environment variables before running project components.

### 4. Explore the project

```bash
uv run python --version
```

*Training and inference commands will be documented as the corresponding pipeline components are implemented.*

## 📊 Expected Workflow

The intended machine learning lifecycle:

```text
Data Collection
      |
      v
Data Validation
      |
      v
Data Preprocessing
      |
      v
Feature Engineering
      |
      v
Model Training
      |
      v
Model Evaluation
      |
      v
Experiment Tracking
      |
      v
Model Versioning
      |
      v
API & Docker Deployment
      |
      v
Monitoring & Drift Detection
```

## 📚 Documentation

Project documentation and development progress are maintained in:

- `docs/` — Technical documentation and architecture.
- `Phase_Completion.md` — Phase-wise development progress.
- `configs/` — Configuration management.

## 💡 Motivation

I'm building this project to move beyond traditional machine learning model development and understand how machine learning systems are engineered, automated, deployed, and maintained in production environments.

This is a continuous learning project, and the architecture and technology stack may evolve as I explore new MLOps concepts.

## 📌 Project Status

🚧 **Under Active Development**

This repository documents my hands-on journey into Machine Learning Operations, from foundational ML workflows to production-oriented deployment practices.

---

**Developed by [Sudhanshu Rajput](https://github.com/rajputsudhanshu027)**

*Learning. Building. Experimenting. Improving.*
