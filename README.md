# Project Clove 📸

Welcome to **Project Clove**, a cutting-edge, AI-powered photo management and sharing ecosystem. Clove revolutionizes how photos are collected and distributed at events (weddings, parties, concerts) by leveraging advanced facial recognition to automatically deliver personalized galleries to guests.

---

## 📂 Project Structure & Modules

This repository is organized as a monorepo containing the following core modules:

| Module | Description | Tech Stack |
| :--- | :--- | :--- |
| **[clove-api](https://github.com/abhinavsingh0923/clove-api)** | The backend "brain" of the ecosystem. Handles AI matching, user management, and event orchestration. | Python, Django, DRF, AWS Rekognition, PostgreSQL, DynamoDB |
| **[clove-app](https://github.com/abhinavsingh0923/clove-app)** | The primary mobile interface for guests and contributors. | React Native, Expo, TypeScript, Zustand |
| **[clove-web](https://github.com/abhinavsingh0923/clove-web)** | A premium management dashboard for event hosts and organizers. | Next.js 16, TypeScript, Tailwind CSS 4, Zustand |
| **[clove-infra](https://github.com/abhinavsingh0923/clove-infra)** | Infrastructure as Code for production deployment on AWS. | Terraform, EKS Auto Mode, ArgoCD, LGTM Stack |

---

## 🏛️ High-Level Architecture

Clove is designed for massive scalability and high-concurrency image processing using a cloud-native architecture.

```mermaid
graph TD
    User([User / Guest])
    Host([Event Host])
    
    subgraph Mobile_Interface["Mobile App (Expo)"]
        User
    end
    
    subgraph Web_Portal["Web Dashboard (Next.js)"]
        Host
    end
    
    subgraph Backend_Infrastructure["API & Logic (Django/EKS)"]
        API["Django API (DRF)"]
        Rek["AWS Rekognition (AI)"]
        DDB[("DynamoDB (Face Index)")]
    end
    
    subgraph Storage_Layer["Cloud Storage"]
        S3[("AWS S3 (Images)")]
    end

    User -->|Selfie / Join| API
    Host -->|Manage / Bulk Upload| API
    API -->|Index / Match| Rek
    Rek -->|Cache Metadata| DDB
    API -->|Presigned URLs| S3
    User -.->|Direct Upload/Download| S3
    Host -.->|Bulk Upload| S3
```

---

## 🚀 Key Features

- **🤳 Automated Face Matching**: Register a selfie once and automatically receive every photo you appear in across all joined events.
- **⚡ Direct S3 Streaming**: Bypasses backend bottlenecks by uploading media directly to AWS S3 using SigV4 signed URLs.
- **📊 Real-time Dashboard**: Comprehensive web-based management for hosts to oversee participants, galleries, and upload stats.
- **🛡️ Zero-Secret Infrastructure**: Hardened AWS security using IRSA (IAM Roles for Service Accounts) and EKS Auto Mode.
- **📈 Professional Observability**: Fully integrated LGTM stack (Loki, Grafana, Tempo, Prometheus) for real-time monitoring and logging.

---

## 🛠️ Tech Stack Overview

### Frontend & Mobile
- **Frameorks**: Next.js 16 (Web), Expo SDK 54 (Mobile)
- **Languages**: TypeScript (Strict Typings)
- **Styling**: Tailwind CSS 4, Framer Motion, Reanimated
- **State**: Zustand

### Backend & AI
- **Framework**: Django REST Framework (Python 3.14+)
- **AI/ML**: AWS Rekognition (Facial Analysis & Indexing)
- **Databases**: PostgreSQL (Relational), DynamoDB (High-speed metadata)
- **Authentication**: Stateless JWT (SimpleJWT)

### Infrastructure & DevOps
- **Cloud**: AWS (EKS Auto Mode)
- **IaC**: Terraform
- **Deployment**: GitOps via ArgoCD
- **Monitoring**: Grafana, Prometheus, Loki, Alloy

---

## 🏁 Getting Started

To get started with individual components, please refer to their respective documentation:

1.  **Backend**: See [clove-api/README.md](https://github.com/abhinavsingh0923/clove-api/blob/master/README.md)
2.  **Mobile App**: See [clove-app/README.md](https://github.com/abhinavsingh0923/clove-app/blob/master/README.md)
3.  **Web Dashboard**: See [clove-web/README.md](https://github.com/abhinavsingh0923/clove-web/blob/master/README.md)
4.  **Infrastructure**: See [clove-infra/README.md](https://github.com/abhinavsingh0923/clove-infra/blob/master/README.md)

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

---

*Build by Abhinav Singh*
