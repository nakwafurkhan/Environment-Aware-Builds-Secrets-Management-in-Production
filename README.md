# Project Name - Multi-Environment Deployment Guide

## Environment Configuration

This project supports three environments:
- **Development**: Local development with test data
- **Staging**: Pre-production testing environment
- **Production**: Live production environment

### Environment Files

- `.env.development` - Local development settings
- `.env.staging` - Staging environment settings
- `.env.production` - Production environment settings
- `.env.example` - Template file (committed to Git)

**⚠️ Important:** Actual `.env.*` files are gitignored and never committed.

## Build Commands
```bash
# Development
npm run build:development

# Staging
npm run build:staging

# Production
npm run build:production
```

## Secrets Management

### GitHub Secrets
We use GitHub Secrets for CI/CD:
- `STAGING_DATABASE_URL` - Staging database connection
- `STAGING_API_SECRET_KEY` - Staging API key
- `PRODUCTION_DATABASE_URL` - Production database
- `PRODUCTION_API_SECRET_KEY` - Production API key

### How Secrets Are Loaded
1. Secrets are stored in GitHub repository settings
2. GitHub Actions workflow injects them as environment variables during build
3. Never hardcoded or committed to version control

## Security Checklist
- ✅ All `.env` files are in `.gitignore`
- ✅ Only `.env.example` is committed
- ✅ Secrets stored in GitHub Secrets / AWS Parameter Store
- ✅ No hardcoded credentials in code
- ✅ Environment-specific builds tested

## Why Multi-Environment Setup Matters

**Environment segregation prevents:**
- Accidental production data corruption
- Staging/dev credentials leaking to production
- Configuration drift between environments

**Secure secret management ensures:**
- Credentials are encrypted at rest
- Access is controlled and auditable
- Secrets rotate without code changes

## Case Study Response: "The Staging Secret That Broke Production"

**What went wrong:**
A developer used staging database credentials in production, causing data corruption.

**How our setup prevents this:**

1. **Separate Environment Files**: Each environment has its own `.env` file with distinct configurations
2. **GitHub Secrets**: Production and staging secrets are stored separately and injected by CI/CD
3. **Build Scripts**: `npm run build:production` only loads production secrets
4. **Automated Deployment**: GitHub Actions ensures the correct environment variables are used based on the branch

**Prevention mechanisms:**
- CI/CD pipeline automatically selects correct secrets based on target environment
- No manual copying of credentials between environments
- Secrets are never in codebase, eliminating human error
- Branch-based deployments ensure staging branch → staging env, main → production

## Challenges Faced & Solutions

**Challenge 1:** Environment variables not loading in Next.js
- **Solution:** Used `NEXT_PUBLIC_` prefix for client-side variables

**Challenge 2:** Accidentally committed .env.staging
- **Solution:** Added comprehensive `.gitignore` rules and verified with `git status`

**Challenge 3:** GitHub Actions not finding secrets
- **Solution:** Ensured secret names matched exactly in workflow file

## Local Development Setup

1. Copy `.env.example` to `.env.development`
2. Fill in your local development values
3. Run `npm run build:development`
4. Never commit your `.env.development` file