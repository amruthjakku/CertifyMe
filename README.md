# 🎓 CertifyMe
> **Recognize. Reward. Verify.**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-in%20development-yellow.svg)]()
[![GitLab](https://img.shields.io/badge/GitLab-OAuth-orange.svg)]()
[![Supabase](https://img.shields.io/badge/Supabase-Database-green.svg)]()

A lightweight, scalable platform for issuing, verifying, and sharing digital certificates for workshops, cohorts, and communities.

## 📋 Table of Contents
- [🌟 Why CertifyMe?](#-why-certifyme)
- [🏗️ System Architecture](#️-system-architecture)
- [🧩 Features](#-features)
- [⚙️ Tech Stack](#️-tech-stack)
- [🚀 Quick Start](#-quick-start)
- [📦 Project Structure](#-project-structure)
- [🔄 Workflow](#-workflow)
- [🛠️ Development](#️-development)
- [📊 Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

## 🌟 Why CertifyMe?

- ✅ **Simple & Memorable**: Professional yet friendly platform for digital certification
- 🔧 **Highly Extensible**: Easy to brand and extend (CertifyMe for SoAI, BharatVerse, etc.)
- 🎯 **Clear Purpose**: Instant recognition as a certification platform
- 🚀 **Scalable Architecture**: Grow from single org to multi-tenant platform
- 🔒 **Secure & Verifiable**: QR codes and unique IDs for authenticity

## 🏗️ System Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        A[Streamlit App<br/>Dashboard & Admin Panel]
        B[Public Verification Page]
    end
    
    subgraph "Authentication"
        C[GitLab OAuth]
        D[Session Management]
    end
    
    subgraph "Backend Services"
        E[API Gateway]
        F[Certificate Service]
        G[Notification Service]
        H[Analytics Service]
    end
    
    subgraph "Data Layer"
        I[(Supabase<br/>PostgreSQL)]
        J[Supabase Storage<br/>PDFs & Badges]
    end
    
    subgraph "External Services"
        K[Email Service]
        L[QR Generator]
    end
    
    A --> C
    C --> D
    D --> E
    B --> E
    E --> F
    E --> G
    E --> H
    F --> L
    F --> I
    F --> J
    G --> K
    G --> I
    H --> I
```

### Component Interaction Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                           User Journey                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    │
│  │  Login   │───▶│Dashboard │───▶│ Attend   │───▶│ Receive  │    │
│  │ GitLab   │    │   View   │    │ Session  │    │ Certificate│   │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘    │
│       │               │               │               │            │
│       ▼               ▼               ▼               ▼            │
│  ┌──────────────────────────────────────────────────────────┐     │
│  │                    Backend Services                      │     │
│  │  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐       │     │
│  │  │  Auth  │  │Session │  │  Cert  │  │ Verify │       │     │
│  │  │Service │  │Manager │  │Generator│  │Service │       │     │
│  │  └────────┘  └────────┘  └────────┘  └────────┘       │     │
│  └──────────────────────────────────────────────────────────┘     │
│                           │                                        │
│                           ▼                                        │
│                    ┌─────────────┐                                │
│                    │  Database   │                                │
│                    │  Supabase   │                                │
│                    └─────────────┘                                │
└─────────────────────────────────────────────────────────────────────┘
```

## 🧩 Features

### ✅ MVP Features (Phase 1)
| Feature | Description | Status |
|---------|-------------|--------|
| 🔐 GitLab OAuth | Secure authentication via GitLab | 🔄 Planned |
| 📊 Participant Dashboard | View sessions & certificates | 🔄 Planned |
| 👨‍💼 Admin Panel | Manage sessions & attendees | 🔄 Planned |
| 📜 Certificate Generator | PDF with QR code | 🔄 Planned |
| ✔️ Verification Page | Public certificate verification | 🔄 Planned |

### 🌱 Extended Features (Phase 2-3)
| Feature | Description | Priority |
|---------|-------------|----------|
| 🏆 Badge System | LinkedIn-shareable achievements | High |
| 📧 Email Notifications | Automated certificate delivery | High |
| 📈 Analytics Dashboard | Completion rates & insights | Medium |
| 🔄 Auto Attendance | Zoom/Meet integration | Medium |
| 🏢 Multi-Organization | Multiple orgs on one platform | Low |
| 🤖 AI Skills Summary | Auto-generated skill reports | Low |

## ⚙️ Tech Stack

```yaml
Frontend:
  Primary: Streamlit (MVP)
  Future: Next.js / SvelteKit
  Styling: Tailwind CSS

Authentication:
  Provider: GitLab OAuth
  Manager: Supabase Auth

Backend:
  Language: Python 3.11+
  Framework: FastAPI
  Database: PostgreSQL (Supabase)

Services:
  Certificate Generation:
    - ReportLab (PDF creation)
    - qrcode (QR generation)
    - Pillow (Image processing)
  
  Storage:
    - Supabase Storage
    - Future: AWS S3

Deployment:
  Containerization: Docker
  Orchestration: Kubernetes (production)
  CI/CD: GitLab CI
```

## 🚀 Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+ (for future frontend)
- Docker & Docker Compose
- GitLab OAuth Application credentials
- Supabase account

### Installation

```bash
# Clone the repository
git clone https://gitlab.com/soai/certifyme.git
cd certifyme

# Set up Python virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your credentials

# Run database migrations
python scripts/migrate.py

# Start the application
streamlit run frontend/app.py
```

## 📦 Project Structure

```
certifyme/
│
├── 📁 frontend/                 # Frontend application
│   ├── app.py                  # Main Streamlit app
│   ├── pages/                  # Streamlit pages
│   ├── components/             # Reusable UI components
│   └── README.md              # Frontend documentation
│
├── 📁 backend/                  # Backend services
│   ├── api/                   # API endpoints
│   │   ├── auth/             # Authentication endpoints
│   │   ├── certificates/     # Certificate endpoints
│   │   └── sessions/         # Session management
│   │
│   └── services/              # Business logic services
│       ├── auth/             # Auth service
│       ├── certificate/      # Certificate generation
│       ├── storage/          # File storage service
│       └── notification/     # Email/notification service
│
├── 📁 database/                 # Database related
│   ├── migrations/            # Database migrations
│   ├── seeds/                # Seed data
│   └── schema.sql            # Database schema
│
├── 📁 shared/                   # Shared utilities
│   ├── utils/                # Utility functions
│   └── types/                # Type definitions
│
├── 📁 config/                   # Configuration files
│   ├── settings.py           # App settings
│   └── constants.py          # Constants
│
├── 📁 tests/                    # Test suite
│   ├── unit/                 # Unit tests
│   └── integration/          # Integration tests
│
├── 📁 docs/                     # Documentation
│   ├── api/                  # API documentation
│   ├── architecture/         # Architecture docs
│   └── deployment/           # Deployment guides
│
├── 📁 deployment/               # Deployment configs
│   ├── docker/               # Docker files
│   └── kubernetes/           # K8s manifests
│
├── 📁 scripts/                  # Utility scripts
│   ├── setup.sh              # Setup script
│   └── migrate.py            # Migration runner
│
├── .env.example               # Environment variables template
├── .gitignore                # Git ignore file
├── docker-compose.yml        # Docker compose config
├── requirements.txt          # Python dependencies
├── package.json             # Node dependencies (future)
├── CONTRIBUTING.md          # Contribution guidelines
├── LICENSE                  # License file
└── README.md               # This file
```

## 🔄 Workflow

### Certificate Generation Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth Service
    participant C as Certificate Service
    participant D as Database
    participant S as Storage
    participant E as Email Service

    U->>F: Complete Session
    F->>A: Verify User
    A->>F: Auth Token
    F->>C: Request Certificate
    C->>D: Check Completion
    D->>C: Completion Status
    C->>C: Generate PDF + QR
    C->>S: Store Certificate
    S->>C: Storage URL
    C->>D: Save Cert Record
    C->>E: Send Email
    E->>U: Certificate Email
    C->>F: Certificate URL
    F->>U: Download Link
```

### Verification Flow

```
┌──────────────────────────────────────────────────────┐
│                 Certificate Verification              │
├──────────────────────────────────────────────────────┤
│                                                      │
│   Public User                   System              │
│       │                           │                 │
│       ├──── Scan QR / Enter ID ──▶│                 │
│       │                           │                 │
│       │                     ┌─────▼─────┐          │
│       │                     │  Verify   │          │
│       │                     │  Service  │          │
│       │                     └─────┬─────┘          │
│       │                           │                 │
│       │                     ┌─────▼─────┐          │
│       │                     │ Database  │          │
│       │                     │  Lookup   │          │
│       │                     └─────┬─────┘          │
│       │                           │                 │
│       │◀──── Return Details ──────┤                 │
│       │                           │                 │
│   ✅ Valid                    ❌ Invalid           │
│                                                      │
└──────────────────────────────────────────────────────┘
```

## 🛠️ Development

### Module Ownership

| Module | Owner | Description |
|--------|-------|-------------|
| Frontend | @frontend-team | Streamlit dashboard & UI |
| Auth Service | @auth-team | GitLab OAuth & sessions |
| Certificate Service | @cert-team | PDF generation & QR codes |
| Storage Service | @storage-team | File management |
| Database | @data-team | Schema & migrations |
| DevOps | @devops-team | Deployment & CI/CD |

### Development Guidelines

1. **Branch Strategy**
   - `main` - Production ready code
   - `develop` - Development branch
   - `feature/*` - Feature branches
   - `hotfix/*` - Critical fixes

2. **Commit Convention**
   ```
   <type>(<scope>): <subject>
   
   Types: feat, fix, docs, style, refactor, test, chore
   Example: feat(auth): add GitLab OAuth integration
   ```

3. **Code Review Process**
   - All PRs require 1 approval
   - Run tests before merging
   - Update documentation

## 📊 Roadmap

### Phase 1: MVP (Week 1)
```
Day 1-2: Foundation
├── ✅ Project Setup
├── 🔄 GitLab OAuth Integration
└── 🔄 Database Schema

Day 3-4: Core Features
├── 🔄 Admin Panel
├── 🔄 Certificate Generator
└── 🔄 Verification System
```

### Phase 2: Enhancement (Week 2)
```
Day 5-6: Extended Features
├── 🔄 Badge System
├── 🔄 Email Notifications
└── 🔄 Analytics Dashboard
```

### Phase 3: Scale (Week 3)
```
Day 7-8: Platform Features
├── 🔄 Multi-Organization Support
├── 🔄 AI Skills Summary
└── 🔄 Advanced Integrations
```

## 🎨 Certificate Template

```
┌─────────────────────────────────────────────────────────┐
│                      [LOGO]                            │
│                                                         │
│              CERTIFICATE OF COMPLETION                 │
│                                                         │
│                 This is to certify that                │
│                                                         │
│                    [PARTICIPANT NAME]                  │
│                                                         │
│          has successfully completed the                │
│                                                         │
│                   [WORKSHOP TITLE]                     │
│                                                         │
│                    on [DATE]                          │
│                                                         │
│     Topics Covered: [TOPIC 1, TOPIC 2, TOPIC 3]      │
│                                                         │
│   ┌────────┐                              ┌─────────┐ │
│   │   QR   │    [SIGNATURE]               │  SEAL   │ │
│   │  CODE  │    Issued by: [ORG]          │         │ │
│   └────────┘    Cert ID: [UNIQUE_ID]      └─────────┘ │
└─────────────────────────────────────────────────────────┘
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### How to Contribute
1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- SoAI Community for the initiative
- Contributors and maintainers
- Open source libraries used in this project

## 📞 Contact

- **Project Lead**: [Your Name]
- **Email**: certifyme@soai.org
- **GitLab**: https://gitlab.com/soai/certifyme
- **Documentation**: https://docs.certifyme.soai.org

---

<div align="center">
  Made with ❤️ by the SoAI Community
</div>
