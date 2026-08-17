# Django CI/CD Deployment Guide

## 🚀 Quick Start

### Prerequisites
- GitHub account
- Heroku account (for Heroku deployment) or another hosting platform
- Python 3.11+

---

## 📋 Setup Steps

### 1. Initialize Git Repository (if not already done)

\`\`\`bash
git init
git add .
git commit -m "Initial commit"
\`\`\`

### 2. Create GitHub Repository

1. Go to [GitHub](https://github.com/new)
2. Create a new repository
3. Add remote to your local repository:

\`\`\`bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
\`\`\`

### 3. Configure GitHub Secrets (For Deployment)

Go to your GitHub repository → **Settings** → **Secrets and variables** → **Actions**

Add the following secrets:

#### For Heroku Deployment:
- **HEROKU_API_KEY**: Get from [Heroku Account Settings](https://dashboard.heroku.com/account/applications/authorizations/new)
- **HEROKU_APP_NAME**: Your Heroku app name

#### For Railway Deployment:
- **RAILWAY_TOKEN**: Get from Railway dashboard

---

## 🔄 GitHub Actions Workflow

The CI/CD pipeline automatically:

1. **On every push to `main` or `develop`:**
   - ✅ Runs all Django tests
   - ✅ Checks code style with flake8
   - ✅ Checks code formatting with black
   - ✅ Checks import sorting with isort
   - ✅ Runs security scans with bandit
   - ✅ Checks for vulnerable dependencies

2. **On push to `main` (if all checks pass):**
   - 🚀 Automatically deploys to your configured platform

### Workflow Files

- `.github/workflows/ci.yml` - Main CI/CD pipeline

---

## 🌍 Deployment Options

### Option 1: Heroku (Recommended for beginners)

#### Setup:

1. Install Heroku CLI
2. Create Heroku app:
\`\`\`bash
heroku create your-app-name
\`\`\`

3. Add environment variables:
\`\`\`bash
heroku config:set SECRET_KEY="your-secret-key"
heroku config:set DEBUG=False
heroku config:set ALLOWED_HOSTS="your-app-name.herokuapp.com"
\`\`\`

4. Add PostgreSQL addon:
\`\`\`bash
heroku addons:create heroku-postgresql:hobby-dev
\`\`\`

5. Set GitHub secrets (see step 3 above)

6. Push and deploy:
\`\`\`bash
git push origin main
\`\`\`

---

### Option 2: Railway.app

Railway makes deployment simple. Setup:

1. Go to [Railway.app](https://railway.app)
2. Connect your GitHub repo
3. Railway auto-detects Django and sets up deployments
4. Add environment variables in Railway dashboard
5. Deploy on every push to main

---

### Option 3: Docker Deployment (Any Platform)

The `Dockerfile` is included. Deploy with:

\`\`\`bash
docker build -t my-django-app .
docker run -p 8000:8000 my-django-app
\`\`\`

Supports deployment to:
- AWS ECS
- Google Cloud Run
- Azure Container Instances
- DigitalOcean App Platform

---

## 🔧 Environment Variables

Copy `.env.example` to `.env` and configure:

\`\`\`bash
cp .env.example .env
\`\`\`

Edit `.env` with your settings. In production, use platform-specific secret management.

---

## 🧪 Local Testing

### Run tests locally:

\`\`\`bash
pip install -r requirements-dev.txt
python manage.py test
\`\`\`

### Check code quality:

\`\`\`bash
# Style check
flake8 . --exclude=.venv,migrations

# Format check
black --check .

# Import sorting
isort --check-only .

# Security scan
bandit -r .
\`\`\`

---

## 📊 Monitoring

### GitHub Actions

View workflow runs at:
`https://github.com/YOUR_USERNAME/YOUR_REPO/actions`

### Heroku Logs

\`\`\`bash
heroku logs --tail
\`\`\`

---

## 🛠️ Troubleshooting

### Deployment fails with "SECRET_KEY not set"
→ Set `SECRET_KEY` in GitHub Secrets or platform environment variables

### Database errors after deployment
→ Run: `heroku run python manage.py migrate`

### Static files not loading
→ Check that `STATIC_ROOT` and `STATIC_URL` are configured correctly

### Application won't start
→ Check logs: `heroku logs --tail` or your platform's log viewer

---

## 📚 Next Steps

1. Customize the CI/CD pipeline in `.github/workflows/ci.yml`
2. Add more tests to `hello/tests.py`
3. Configure custom domains
4. Set up monitoring and alerts
5. Enable branch protection rules in GitHub

---

## 🔐 Security Best Practices

✅ Never commit `.env` file
✅ Use GitHub Secrets for sensitive data
✅ Enable branch protection on main
✅ Require CI checks before merging PRs
✅ Regularly update dependencies
✅ Run security scans regularly

---

## 📖 Useful Resources

- [Django Deployment Checklist](https://docs.djangoproject.com/en/5.0/howto/deployment/checklist/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Heroku Django Deployment](https://devcenter.heroku.com/articles/deploying-python)
- [Railway Documentation](https://docs.railway.app/)
