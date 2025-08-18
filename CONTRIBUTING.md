# 🤝 Contributing to CertifyMe

Thank you for your interest in contributing to CertifyMe! This document provides guidelines and instructions for contributing to the project.

## 📋 Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Module Ownership](#module-ownership)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)
- [Pull Request Process](#pull-request-process)
- [Communication](#communication)

## 📜 Code of Conduct

### Our Pledge
We are committed to providing a friendly, safe, and welcoming environment for all contributors.

### Expected Behavior
- Be respectful and inclusive
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy towards other community members

## 🚀 Getting Started

### Prerequisites
1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://gitlab.com/YOUR_USERNAME/certifyme.git
   cd certifyme
   ```

3. Add upstream remote:
   ```bash
   git remote add upstream https://gitlab.com/soai/certifyme.git
   ```

4. Set up development environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

## 🔄 Development Workflow

### Branch Naming Convention
```
feature/    - New features
bugfix/     - Bug fixes
hotfix/     - Critical production fixes
docs/       - Documentation updates
refactor/   - Code refactoring
test/       - Test additions/modifications
```

Examples:
- `feature/gitlab-oauth`
- `bugfix/certificate-generation`
- `docs/api-documentation`

### Workflow Steps

1. **Create a new branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Follow coding standards
   - Write/update tests
   - Update documentation

3. **Commit your changes**
   ```bash
   git add .
   git commit -m "feat(module): description of change"
   ```

4. **Keep your branch updated**
   ```bash
   git fetch upstream
   git rebase upstream/develop
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request**

## 👥 Module Ownership

Each module has designated owners responsible for code reviews and maintenance:

| Module | Owner Team | Contact | Responsibilities |
|--------|------------|---------|------------------|
| Frontend | @frontend-team | #certifyme-frontend | UI/UX, Streamlit app |
| Auth Service | @auth-team | #certifyme-auth | OAuth, sessions |
| Certificate Service | @cert-team | #certifyme-certificates | PDF generation, verification |
| Database | @data-team | #certifyme-data | Schema, migrations |
| API | @backend-team | #certifyme-backend | REST endpoints |
| DevOps | @devops-team | #certifyme-devops | CI/CD, deployment |

### Responsibilities
- Module owners review PRs for their modules
- Ensure module documentation is up-to-date
- Coordinate with other teams for integrations
- Maintain module-specific tests

## 📝 Coding Standards

### Python Code Style
We follow PEP 8 with some modifications:
```python
# Good
def calculate_certificate_hash(cert_id: str, user_id: str) -> str:
    """
    Calculate SHA-256 hash for certificate verification.
    
    Args:
        cert_id: Unique certificate identifier
        user_id: User identifier
    
    Returns:
        str: Hexadecimal hash string
    """
    return hashlib.sha256(f"{cert_id}:{user_id}".encode()).hexdigest()
```

### Code Quality Tools
```bash
# Format code
black .

# Lint code
flake8 .

# Type checking
mypy .

# Sort imports
isort .
```

### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Test additions/modifications
- `chore`: Maintenance tasks

Example:
```
feat(auth): implement GitLab OAuth integration

- Added OAuth flow handler
- Implemented token management
- Added user session creation

Closes #123
```

## 🧪 Testing Guidelines

### Test Structure
```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
├── e2e/           # End-to-end tests
└── fixtures/      # Test data
```

### Writing Tests
```python
# Example test
def test_certificate_generation():
    """Test certificate PDF generation."""
    # Arrange
    user_data = {"name": "John Doe", "email": "john@example.com"}
    session_data = {"title": "Python Workshop", "date": "2024-01-01"}
    
    # Act
    cert = generate_certificate(user_data, session_data)
    
    # Assert
    assert cert is not None
    assert cert.format == "PDF"
    assert user_data["name"] in cert.content
```

### Test Coverage Requirements
- Minimum 80% code coverage
- All new features must include tests
- Bug fixes should include regression tests

### Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=certifyme

# Run specific module tests
pytest tests/unit/auth/

# Run with verbose output
pytest -v
```

## 📚 Documentation

### Documentation Requirements
1. **Code Documentation**
   - All functions/classes must have docstrings
   - Complex logic should have inline comments
   - Type hints for all function parameters

2. **Module Documentation**
   - Update module README when adding features
   - Document API endpoints in OpenAPI format
   - Include examples for complex features

3. **User Documentation**
   - Update main README for user-facing changes
   - Add guides for new features
   - Include screenshots/diagrams where helpful

### Documentation Style
```python
def process_attendance(
    session_id: str,
    attendee_list: List[Dict[str, Any]],
    mark_complete: bool = False
) -> AttendanceResult:
    """
    Process attendance for a workshop session.
    
    This function validates attendee data, updates the database,
    and optionally marks the session as complete.
    
    Args:
        session_id: Unique identifier for the session
        attendee_list: List of attendee dictionaries containing
            - user_id: str
            - attended: bool
            - completion_percentage: float
        mark_complete: Whether to mark session as complete
    
    Returns:
        AttendanceResult: Object containing:
            - processed_count: int
            - errors: List[str]
            - session_status: str
    
    Raises:
        SessionNotFoundError: If session_id doesn't exist
        ValidationError: If attendee data is invalid
    
    Example:
        >>> result = process_attendance(
        ...     "SESSION-123",
        ...     [{"user_id": "USER-456", "attended": True, "completion_percentage": 100.0}],
        ...     mark_complete=True
        ... )
        >>> print(result.processed_count)
        1
    """
    # Implementation here
    pass
```

## 🔀 Pull Request Process

### Before Creating a PR
- [ ] Code follows style guidelines
- [ ] Tests pass locally
- [ ] Documentation is updated
- [ ] Branch is up-to-date with develop

### PR Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Checklist
- [ ] Code follows project style
- [ ] Self-review completed
- [ ] Documentation updated
- [ ] No console.log/print statements
- [ ] No hardcoded values

## Screenshots (if applicable)
Add screenshots here

## Related Issues
Closes #(issue number)
```

### Review Process
1. **Automatic Checks**
   - CI/CD pipeline must pass
   - Code coverage maintained
   - No merge conflicts

2. **Code Review**
   - At least 1 approval required
   - Module owner should review
   - Address all feedback

3. **Merge Strategy**
   - Squash and merge for features
   - Regular merge for releases
   - Rebase for small fixes

## 💬 Communication

### Channels
- **GitLab Issues**: Bug reports, feature requests
- **Slack**: Daily communication
  - #certifyme-general: General discussion
  - #certifyme-dev: Development discussion
  - Module-specific channels
- **Weekly Sync**: Thursdays 3 PM IST
- **Email**: certifyme@soai.org

### Getting Help
1. Check documentation
2. Search existing issues
3. Ask in Slack channels
4. Create an issue if needed

### Response Times
- **Critical issues**: Within 2 hours
- **PRs**: Within 24 hours
- **General questions**: Within 48 hours

## 🏆 Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Eligible for CertifyMe certificates!

## 📈 Contribution Metrics

We track:
- Number of PRs merged
- Code coverage improvements
- Documentation contributions
- Bug fixes
- Feature implementations

Top contributors receive special recognition!

---

## 🆘 Need Help?

If you need help getting started:
1. Join our Slack workspace
2. Attend office hours (Wednesdays 4 PM IST)
3. Reach out to module owners
4. Check our [FAQ](docs/FAQ.md)

Thank you for contributing to CertifyMe! 🎉

---

**Last Updated**: [Date]  
**Maintained by**: CertifyMe Core Team
