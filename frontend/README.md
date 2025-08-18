# 📱 Frontend Module - CertifyMe

## 🎯 Module Overview
The frontend module provides the user interface for CertifyMe using Streamlit for MVP and will evolve to Next.js/SvelteKit for production.

## 👥 Module Owner
**Team**: @frontend-team  
**Lead**: [Team Lead Name]  
**Slack Channel**: #certifyme-frontend

## 🏗️ Architecture

```
frontend/
├── app.py                 # Main Streamlit application
├── pages/                 # Multi-page app structure
│   ├── 1_🏠_Dashboard.py    # User dashboard
│   ├── 2_👨‍💼_Admin.py        # Admin panel
│   ├── 3_📜_Certificates.py # Certificate management
│   └── 4_✔️_Verify.py       # Public verification
├── components/            # Reusable UI components
│   ├── auth/             # Authentication components
│   ├── charts/           # Analytics charts
│   └── forms/            # Form components
├── static/               # Static assets
│   ├── css/             # Custom styles
│   └── images/          # Images and logos
└── utils/               # Frontend utilities
    ├── session.py       # Session management
    └── validators.py    # Input validation
```

## 🛠️ Development Setup

### Prerequisites
- Python 3.11+
- Streamlit 1.28+
- Access to Supabase project

### Local Development
```bash
# Navigate to frontend directory
cd frontend/

# Install dependencies
pip install -r requirements.txt

# Run Streamlit app
streamlit run app.py --server.port 8501
```

## 📝 Key Features to Implement

### Phase 1 (MVP)
- [ ] GitLab OAuth integration
- [ ] User dashboard layout
- [ ] Session enrollment view
- [ ] Certificate display
- [ ] Admin panel basic UI
- [ ] Verification page

### Phase 2
- [ ] Badge gallery
- [ ] Analytics dashboards
- [ ] Profile management
- [ ] Notification center

## 🔌 API Integration Points

| Endpoint | Purpose | Status |
|----------|---------|--------|
| `/auth/login` | GitLab OAuth | 🔄 Pending |
| `/api/sessions` | Get user sessions | 🔄 Pending |
| `/api/certificates` | Fetch certificates | 🔄 Pending |
| `/api/verify` | Verify certificate | 🔄 Pending |

## 🎨 Design System

### Colors
- Primary: `#6366F1` (Indigo)
- Secondary: `#10B981` (Emerald)
- Success: `#22C55E`
- Warning: `#F59E0B`
- Error: `#EF4444`

### Components Library
- Buttons: Primary, Secondary, Ghost
- Forms: Input, Select, Textarea
- Cards: Certificate, Session, Badge
- Modals: Confirmation, Error, Success

## 📊 State Management

```python
# Session State Structure
st.session_state = {
    'user': {
        'id': str,
        'name': str,
        'email': str,
        'role': str  # 'participant' | 'admin'
    },
    'auth_token': str,
    'current_page': str,
    'certificates': [],
    'sessions': []
}
```

## 🧪 Testing

### Unit Tests
```bash
pytest tests/frontend/
```

### Component Testing Checklist
- [ ] Authentication flow
- [ ] Form validations
- [ ] API error handling
- [ ] Responsive design
- [ ] Session management

## 📚 Dependencies

```txt
streamlit==1.28.0
streamlit-authenticator==0.2.3
plotly==5.17.0
pandas==2.1.0
requests==2.31.0
python-dotenv==1.0.0
```

## 🚀 Deployment

### Environment Variables
```env
GITLAB_CLIENT_ID=xxx
GITLAB_CLIENT_SECRET=xxx
SUPABASE_URL=xxx
SUPABASE_KEY=xxx
API_BASE_URL=http://localhost:8000
```

## 📖 Resources

- [Streamlit Documentation](https://docs.streamlit.io)
- [GitLab OAuth Guide](https://docs.gitlab.com/ee/api/oauth2.html)
- [Component Design Patterns](./docs/components.md)

## ⚠️ Known Issues & TODOs

1. **Performance**: Optimize certificate loading for large datasets
2. **Caching**: Implement proper caching strategy
3. **Mobile**: Improve mobile responsiveness
4. **Accessibility**: Add ARIA labels and keyboard navigation

## 🤝 Working with Other Teams

### Backend Team
- API contract: `docs/api/frontend-endpoints.yaml`
- Weekly sync: Thursdays 2 PM

### Design Team
- Figma designs: [Link to Figma]
- Design review: Tuesdays 3 PM

### Certificate Service Team
- PDF template coordination
- Badge format specifications

---

**Last Updated**: [Date]  
**Next Review**: [Date]
