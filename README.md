<div align="center">
  
# 🎓 CertifyMe

### *Recognize. Reward. Verify.*

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-in%20development-yellow.svg)]()
[![GitLab](https://img.shields.io/badge/GitLab-OAuth-orange.svg)]()
[![Supabase](https://img.shields.io/badge/Supabase-Database-green.svg)]()
[![Python](https://img.shields.io/badge/Python-3.11+-success.svg)]()
[![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-ff4b4b.svg)]()

**A lightweight platform for issuing & verifying digital certificates**

[Features](#-key-features) • [Architecture](#-architecture) • [Quick Start](#-quick-start) • [Roadmap](#-roadmap) • [Contributing](CONTRIBUTING.md)

</div>

---

## 🎯 What is CertifyMe?

<div align="center">

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   👨‍🎓 Participants  ──────▶  🎓 Certificates  ──────▶  ✅ Verify │
│                                                             │
│   Login → Attend → Receive → Share → Verify Anywhere       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Simple** • **Secure** • **Scalable**

</div>

## 🌟 Key Features

<table>
<tr>
<td width="50%">

### 🎯 For Participants
- 🔐 **GitLab Login** - One-click access
- 📊 **Dashboard** - Track your achievements
- 📜 **Certificates** - Download anytime
- 🏆 **Badges** - Share on LinkedIn

</td>
<td width="50%">

### 👨‍💼 For Organizers
- 📝 **Session Management** - Create & manage
- ✔️ **Attendance Tracking** - Mark completions
- 📧 **Bulk Generation** - Issue at scale
- 📈 **Analytics** - Track engagement

</td>
</tr>
</table>

## 🏗️ Architecture

<div align="center">

### 🔄 How It Works

```mermaid
graph LR
    A[👨‍🎓 Participant] -->|Login| B[🔐 GitLab OAuth]
    B --> C[📊 Dashboard]
    C --> D[🏆 Earn Certificate]
    D --> E[📥 Download PDF]
    E --> F[🔗 Share with QR]
    F --> G[✅ Anyone Can Verify]
    
    style A fill:#e1f5fe
    style D fill:#c8e6c9
    style G fill:#fff9c4
```

### 🏛️ System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                         CertifyMe Architecture                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                     │
│  🔵 Frontend          🔴 Backend           🟢 Database            │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐    │
│  │  Streamlit   │   │   FastAPI   │   │   Supabase  │    │
│  │  Dashboard   │◀──▶│   Services  │◀──▶│  PostgreSQL │    │
│  │  Admin Panel │   │   Auth API  │   │   Storage   │    │
│  └───────────────┘   └───────────────┘   └───────────────┘    │
│                                                                     │
│  🟡 Services                                                       │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ 🔐 Auth  │ 📄 Certificates │ 📧 Email │ 📈 Analytics │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                                     │
└─────────────────────────────────────────────────────────────────┘
```

</div>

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

<div align="center">

| Layer | Technology | Purpose |
|-------|------------|----------|
| 🌐 **Frontend** | Streamlit | Dashboard & Admin UI |
| 🔐 **Auth** | GitLab OAuth | Secure Authentication |
| ⚙️ **Backend** | FastAPI + Python | REST APIs |
| 🗃️ **Database** | PostgreSQL (Supabase) | Data Storage |
| 📄 **Certificates** | ReportLab + QRCode | PDF Generation |
| ☁️ **Storage** | Supabase Storage | File Management |
| 📦 **Deployment** | Docker + K8s | Containerization |

</div>

## 🚀 Quick Start

### Prerequisites
- 🐍 Python 3.11+
- 🐳 Docker & Docker Compose
- 🔑 GitLab OAuth credentials
- ☁️ Supabase account

### 🏃 Run with Docker (Recommended)
```bash
# Clone & Navigate
git clone https://gitlab.com/soai/certifyme.git
cd certifyme

# Setup Environment
cp .env.example .env
# Edit .env with your credentials

# Start Everything
docker-compose up -d

# Access
# 🌐 Frontend: http://localhost:8501
# 🔧 Backend: http://localhost:8000
# 📧 Mail: http://localhost:8025
```

### 💻 Local Development
```bash
# Setup Python Environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install & Run
pip install -r requirements.txt
streamlit run frontend/app.py
```

## 📦 Project Structure

```
certifyme/
├── 🌐 frontend/          # Streamlit Dashboard
├── ⚙️ backend/           # FastAPI Services  
├── 🗃️ database/          # PostgreSQL Schema
├── 🧩 tests/             # Test Suite
├── 📚 docs/              # Documentation
├── 🐳 deployment/        # Docker/K8s Configs
├── 🔧 scripts/           # Utility Scripts
└── 📄 config files      # .env, docker-compose, etc.
```


## 📊 Roadmap

<div align="center">

```mermaid
gantt
    title CertifyMe Development Timeline
    dateFormat  YYYY-MM-DD
    section Phase 1 MVP
    Project Setup           :done,    p1, 2024-01-01, 1d
    GitLab OAuth           :active,  p2, 2024-01-02, 2d
    Certificate Generator   :         p3, 2024-01-03, 2d
    Verification System    :         p4, 2024-01-04, 1d
    section Phase 2
    Badge System          :         p5, 2024-01-05, 2d
    Email Notifications   :         p6, 2024-01-06, 1d
    Analytics            :         p7, 2024-01-07, 1d
    section Phase 3
    Multi-Org Support    :         p8, 2024-01-08, 2d
```

</div>

## 🎨 Certificate Sample

<div align="center">

<img src="https://via.placeholder.com/600x400/f8f9fa/495057?text=Certificate+Template" alt="Certificate Template" width="600">

**Features:** QR Code • Unique ID • Digital Signature • Verifiable Online

</div>

## 🛠️ Development

### 👥 Module Ownership

| Module | Team | Focus |
|--------|------|--------|
| Frontend | @frontend-team | UI/UX |
| Backend | @backend-team | APIs |
| Auth | @auth-team | Security |
| Certificates | @cert-team | Generation |
| DevOps | @devops-team | Deployment |

### 🔄 Workflow

```mermaid
graph LR
    A[Feature Branch] -->|Code| B[Pull Request]
    B -->|Review| C[Testing]
    C -->|Pass| D[Merge to Develop]
    D -->|Release| E[Production]
```

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

**Quick Steps:**
1. 🍴 Fork the repo
2. 🎯 Create feature branch
3. 📝 Commit changes
4. 🚀 Push to branch
5. 🎤 Open Pull Request

## 📄 License

MIT License - see [LICENSE](LICENSE) file.

## 📞 Contact

**Project Lead:** Jakku Amruth  
**Email:** amruthjakku@gmail.com  
**GitLab:** https://gitlab.com/soai/certifyme  

---

<div align="center">

### 🌟 Star this repo if you find it helpful! 🌟

Made with ❤️ by the **SoAI Community**

[👥 Team](CONTRIBUTING.md) • [📚 Docs](docs/) • [🐛 Issues](https://gitlab.com/soai/certifyme/issues)

</div>
