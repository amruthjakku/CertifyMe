# 🔐 Auth Service Module - CertifyMe

## 🎯 Module Overview
The Auth Service handles GitLab OAuth authentication, session management, and user authorization.

## 👥 Module Owner
**Team**: @auth-team  
**Lead**: [Team Lead Name]  
**Slack Channel**: #certifyme-auth

## 🏗️ Architecture

```
auth/
├── __init__.py
├── oauth/                  # OAuth handlers
│   ├── gitlab_oauth.py    # GitLab OAuth implementation
│   ├── token_manager.py   # Token management
│   └── callback_handler.py # OAuth callbacks
├── session/               # Session management
│   ├── session_manager.py
│   └── session_store.py
├── authorization/         # Role-based access
│   ├── rbac.py           # Role-based access control
│   └── permissions.py    # Permission definitions
├── models/               # Data models
│   ├── user.py
│   └── session.py
└── utils/                # Utilities
    ├── jwt_handler.py    # JWT token handling
    └── validators.py     # Input validation
```

## 🛠️ Development Setup

### Prerequisites
- Python 3.11+
- GitLab OAuth App credentials
- Supabase Auth setup

### Local Development
```bash
# Navigate to service directory
cd backend/services/auth/

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export GITLAB_CLIENT_ID=your_client_id
export GITLAB_CLIENT_SECRET=your_client_secret
export GITLAB_REDIRECT_URI=http://localhost:8501/auth/callback

# Run tests
pytest tests/auth/
```

## 📝 Key Features to Implement

### Phase 1 (MVP)
- [ ] GitLab OAuth flow
- [ ] JWT token generation
- [ ] Session creation/validation
- [ ] Basic role management (participant/admin)
- [ ] Logout functionality

### Phase 2
- [ ] Multi-provider OAuth (Google, GitHub)
- [ ] Two-factor authentication
- [ ] API key management
- [ ] Session timeout handling
- [ ] Permission-based access control

## 🔑 Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant A as Auth Service
    participant G as GitLab
    participant D as Database

    U->>F: Click "Login with GitLab"
    F->>A: Initiate OAuth
    A->>G: Redirect to GitLab
    G->>U: Show consent screen
    U->>G: Approve
    G->>A: Return with code
    A->>G: Exchange code for token
    G->>A: Return access token
    A->>G: Get user info
    G->>A: Return user data
    A->>D: Create/update user
    A->>F: Return JWT token
    F->>U: Redirect to dashboard
```

## 🔌 API Endpoints

| Endpoint | Method | Purpose | Status |
|----------|--------|---------|--------|
| `/auth/login` | GET | Initiate OAuth flow | 🔄 Pending |
| `/auth/callback` | GET | OAuth callback handler | 🔄 Pending |
| `/auth/refresh` | POST | Refresh JWT token | 🔄 Pending |
| `/auth/logout` | POST | Logout user | 🔄 Pending |
| `/auth/verify` | GET | Verify token | 🔄 Pending |
| `/auth/user` | GET | Get current user | 🔄 Pending |

## 📊 Data Models

### User Model
```python
class User:
    id: str
    gitlab_id: str
    email: str
    name: str
    username: str
    avatar_url: str
    role: str  # 'participant' | 'admin' | 'mentor'
    permissions: List[str]
    created_at: datetime
    last_login: datetime
    is_active: bool = True
```

### Session Model
```python
class Session:
    id: str
    user_id: str
    token: str
    refresh_token: str
    expires_at: datetime
    created_at: datetime
    ip_address: str
    user_agent: str
    is_valid: bool = True
```

## 🔒 Security Considerations

1. **Token Storage**: Never store tokens in localStorage, use httpOnly cookies
2. **Token Expiry**: Access tokens expire in 1 hour, refresh tokens in 7 days
3. **CSRF Protection**: Implement state parameter in OAuth flow
4. **Rate Limiting**: Max 5 login attempts per minute
5. **Secure Headers**: Implement security headers (CSP, HSTS, etc.)

## 🎯 Role & Permission Matrix

| Role | Permissions |
|------|-------------|
| **Participant** | view_dashboard, view_certificates, download_certificates |
| **Mentor** | all_participant_permissions, create_sessions, mark_attendance |
| **Admin** | all_permissions |

## 🧪 Testing Strategy

### Unit Tests
```bash
# Test OAuth flow
pytest tests/auth/test_oauth.py

# Test session management
pytest tests/auth/test_session.py

# Test authorization
pytest tests/auth/test_rbac.py
```

### Security Tests
- [ ] Token validation
- [ ] Session hijacking prevention
- [ ] CSRF protection
- [ ] SQL injection prevention
- [ ] Rate limiting

## 📚 Dependencies

```txt
authlib==1.2.1
pyjwt==2.8.0
cryptography==41.0.3
python-jose==3.3.0
passlib==1.7.4
python-multipart==0.0.6
```

## ⚙️ Configuration

### Environment Variables
```env
# GitLab OAuth
GITLAB_CLIENT_ID=xxx
GITLAB_CLIENT_SECRET=xxx
GITLAB_REDIRECT_URI=http://localhost:8501/auth/callback
GITLAB_BASE_URL=https://gitlab.com

# JWT Settings
JWT_SECRET_KEY=xxx
JWT_ALGORITHM=HS256
JWT_EXPIRY_HOURS=1

# Session Settings
SESSION_SECRET=xxx
SESSION_EXPIRY_DAYS=7

# Security
ALLOWED_ORIGINS=http://localhost:8501
RATE_LIMIT_REQUESTS=5
RATE_LIMIT_PERIOD=60
```

## 🔄 Integration Points

### With Frontend
- Login/logout flows
- Token refresh
- User context

### With Backend API
- Token validation middleware
- User context injection
- Permission checking

### With Database
- User storage
- Session tracking
- Audit logs

## ⚠️ Known Issues & TODOs

1. **SSO**: Implement SAML for enterprise SSO
2. **MFA**: Add multi-factor authentication
3. **Account Linking**: Allow linking multiple OAuth providers
4. **Password Recovery**: Implement for non-OAuth users
5. **Audit Logging**: Comprehensive auth event logging

## 📖 Resources

- [GitLab OAuth Documentation](https://docs.gitlab.com/ee/api/oauth2.html)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [OWASP Authentication Guide](https://owasp.org/www-project-cheat-sheets/)

---

**Last Updated**: [Date]  
**Next Review**: [Date]
