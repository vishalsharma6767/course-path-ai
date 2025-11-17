# 🚀 HealthBhai - Deployment Guide

## Overview

This guide covers deploying the **HealthBhai AI Lifestyle Twin** application to production. The stack consists of:

- **Frontend**: Vite + React + TypeScript (Vercel)
- **Database**: Supabase PostgreSQL
- **AI**: OpenAI GPT-4o Mini
- **Auth**: Supabase Auth with Google OAuth

---

## Table of Contents

1. [Pre-Deployment Checklist](#pre-deployment-checklist)
2. [Supabase Setup](#supabase-setup)
3. [Vercel Deployment](#vercel-deployment)
4. [Environment Variables](#environment-variables)
5. [Database Migrations](#database-migrations)
6. [Post-Deployment Testing](#post-deployment-testing)
7. [Monitoring & Maintenance](#monitoring--maintenance)
8. [Rollback Procedures](#rollback-procedures)

---

## Pre-Deployment Checklist

Before deploying to production, ensure:

### Code Quality
- [ ] All TypeScript errors resolved
- [ ] ESLint warnings addressed
- [ ] Production build succeeds locally (`npm run build`)
- [ ] No console.log statements in production code
- [ ] All API endpoints tested

### Security
- [ ] Environment variables secured
- [ ] Supabase RLS policies enabled
- [ ] API rate limiting configured
- [ ] CORS properly configured
- [ ] Input validation implemented
- [ ] XSS protection in place

### Performance
- [ ] Images optimized
- [ ] Bundle size acceptable (<500KB initial)
- [ ] Code splitting implemented
- [ ] Lazy loading for routes
- [ ] API responses cached where appropriate

### Content
- [ ] Privacy policy written
- [ ] Terms of service added
- [ ] About page complete
- [ ] Error messages user-friendly
- [ ] Loading states everywhere

---

## Supabase Setup

### Step 1: Verify Database Schema

1. **Login to Supabase Dashboard**
   ```
   https://supabase.com/dashboard/project/wnuniejsnkwupgchfryc
   ```

2. **Run Migrations**
   - Navigate to SQL Editor
   - Create new query
   - Paste contents from `supabase/migrations/20250117000000_healthbhai_schema.sql`
   - Execute

3. **Verify Tables Created**
   ```sql
   SELECT table_name
   FROM information_schema.tables
   WHERE table_schema = 'public'
     AND table_name LIKE 'healthbhai_%'
   ORDER BY table_name;
   ```

   Expected tables:
   - `healthbhai_users`
   - `healthbhai_daily_tasks`
   - `healthbhai_weekly_plans`
   - `healthbhai_chat_messages`
   - `healthbhai_habit_streaks`

### Step 2: Configure Row Level Security (RLS)

Verify RLS is enabled:

```sql
SELECT tablename, rowsecurity
FROM pg_tables
WHERE schemaname = 'public'
  AND tablename LIKE 'healthbhai_%';
```

All tables should have `rowsecurity = true`.

### Step 3: Setup Authentication

1. **Email Authentication**
   - Go to Authentication → Settings
   - Enable "Enable email confirmations"
   - Customize email templates (optional)
   - Set "Site URL" to production URL

2. **Google OAuth**
   - Go to Authentication → Providers
   - Enable "Google"
   - Add Google Client ID and Secret
   - Add authorized redirect URIs:
     ```
     https://wnuniejsnkwupgchfryc.supabase.co/auth/v1/callback
     ```

3. **Configure Redirect URLs**
   - Development: `http://localhost:5173/**`
   - Production: `https://your-app.vercel.app/**`

### Step 4: API Keys

Get your keys from Supabase → Settings → API:
- `VITE_SUPABASE_URL`: Already set to `https://wnuniejsnkwupgchfryc.supabase.co`
- `VITE_SUPABASE_PUBLISHABLE_KEY`: Already configured (anon/public key)

**Important**: Never use the service_role key in frontend code!

---

## Vercel Deployment

### Step 1: Connect GitHub Repository

1. **Login to Vercel**
   ```
   https://vercel.com
   ```

2. **Import Project**
   - Click "Add New" → "Project"
   - Import from Git
   - Select your GitHub repository
   - Authorize Vercel access if needed

### Step 2: Configure Build Settings

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "installCommand": "npm install",
  "framework": "vite"
}
```

### Step 3: Environment Variables

Add these in Vercel Project Settings → Environment Variables:

```env
# Supabase
VITE_SUPABASE_URL=https://wnuniejsnkwupgchfryc.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
VITE_SUPABASE_PROJECT_ID=wnuniejsnkwupgchfryc

# OpenAI
VITE_OPENAI_API_KEY=sk-proj-your-production-key
VITE_OPENAI_MODEL=gpt-4o-mini
VITE_OPENAI_MAX_TOKENS=1000
VITE_OPENAI_TEMPERATURE=0.7

# App Config
VITE_APP_NAME=HealthBhai
VITE_APP_ENV=production
VITE_APP_URL=https://your-app.vercel.app

# Google API (if used)
VITE_GEN_API_KEY=AIzaSyCMdTYHa9ykbpqSA01SLS_Vobqlhc3_W6E
```

**Tip**: Add variables for all environments:
- Production
- Preview (staging)
- Development

### Step 4: Deploy

1. **Initial Deployment**
   - Click "Deploy"
   - Wait for build to complete (2-5 minutes)
   - Vercel will auto-detect Vite configuration

2. **Check Build Logs**
   - Monitor for errors
   - Ensure all dependencies install correctly
   - Verify build output size

3. **Get Deployment URL**
   - Vercel assigns URL: `https://your-app.vercel.app`
   - Or custom domain if configured

### Step 5: Custom Domain (Optional)

1. **Add Domain in Vercel**
   - Go to Project Settings → Domains
   - Add your domain (e.g., `healthbhai.com`)
   - Follow DNS configuration instructions

2. **Update DNS Records**
   ```
   Type: A
   Name: @
   Value: 76.76.21.21

   Type: CNAME
   Name: www
   Value: cname.vercel-dns.com
   ```

3. **SSL Certificate**
   - Vercel auto-provisions SSL (Let's Encrypt)
   - HTTPS enabled automatically

---

## Environment Variables

### Production Environment

```bash
# .env.production (DO NOT commit to git)

# Supabase
VITE_SUPABASE_URL=https://wnuniejsnkwupgchfryc.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<production_anon_key>
VITE_SUPABASE_PROJECT_ID=wnuniejsnkwupgchfryc

# OpenAI
VITE_OPENAI_API_KEY=<production_openai_key>
VITE_OPENAI_MODEL=gpt-4o-mini
VITE_OPENAI_MAX_TOKENS=1000
VITE_OPENAI_TEMPERATURE=0.7

# App
VITE_APP_NAME=HealthBhai
VITE_APP_ENV=production
VITE_APP_URL=https://healthbhai.vercel.app

# Analytics (optional)
VITE_GA_TRACKING_ID=G-XXXXXXXXXX
VITE_SENTRY_DSN=https://...@sentry.io/...
```

### Staging Environment

```bash
# .env.staging

# Use separate Supabase project or same with different tables
VITE_SUPABASE_URL=https://staging-project.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<staging_anon_key>

# Use separate OpenAI key with lower rate limits
VITE_OPENAI_API_KEY=<staging_openai_key>

VITE_APP_ENV=staging
VITE_APP_URL=https://staging-healthbhai.vercel.app
```

---

## Database Migrations

### Running Migrations

#### Option 1: Supabase Dashboard (Recommended)

1. Go to SQL Editor
2. Paste migration SQL
3. Execute
4. Verify success

#### Option 2: Supabase CLI

```bash
# Install Supabase CLI
npm install -g supabase

# Login
supabase login

# Link to your project
supabase link --project-ref wnuniejsnkwupgchfryc

# Run migrations
supabase db push

# Check migration status
supabase migration list
```

### Migration File Structure

```
supabase/
└── migrations/
    ├── 20250117000000_healthbhai_schema.sql       # Initial schema
    ├── 20250120000000_add_indexes.sql             # Add performance indexes
    └── 20250125000000_add_badges_table.sql        # Future migrations
```

### Creating New Migrations

```bash
# Generate migration file
supabase migration new add_feature_name

# Edit the generated file
vim supabase/migrations/<timestamp>_add_feature_name.sql

# Test locally (if using local Supabase)
supabase db reset

# Push to production
supabase db push
```

---

## Post-Deployment Testing

### Smoke Tests

Run these immediately after deployment:

#### 1. Homepage Load
```bash
curl -I https://your-app.vercel.app
# Expected: 200 OK
```

#### 2. Authentication
- [ ] Sign up with email
- [ ] Email verification received
- [ ] Login works
- [ ] Google OAuth works
- [ ] Logout works

#### 3. Onboarding Flow
- [ ] All 9 questions render
- [ ] Form validation works
- [ ] AI Twin generation succeeds
- [ ] Twin reveal displays correctly
- [ ] Twin naming works
- [ ] Data saves to database

#### 4. Dashboard Features
- [ ] Home dashboard loads
- [ ] AI Orb animates
- [ ] Today's plan displays
- [ ] Task completion works
- [ ] Streak updates correctly
- [ ] Chat interface works

#### 5. AI Functionality
- [ ] Twin creation < 10 seconds
- [ ] Daily plan generation works
- [ ] Chat responses arrive
- [ ] Weekly review generates

### Performance Testing

```bash
# Lighthouse CI (install globally)
npm install -g @lhci/cli

# Run Lighthouse
lhci autorun --collect.url=https://your-app.vercel.app
```

Target scores:
- Performance: > 90
- Accessibility: > 95
- Best Practices: > 90
- SEO: > 90

### Load Testing (Optional)

```bash
# Install k6
brew install k6  # macOS
# or download from k6.io

# Create load test script
cat > load-test.js << 'EOF'
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
  vus: 10, // 10 virtual users
  duration: '30s',
};

export default function () {
  let res = http.get('https://your-app.vercel.app');
  check(res, { 'status was 200': (r) => r.status == 200 });
  sleep(1);
}
EOF

# Run test
k6 run load-test.js
```

---

## Monitoring & Maintenance

### 1. Vercel Analytics

Enable in Vercel Dashboard:
- Go to Project → Analytics
- View real-time visitors
- Monitor Web Vitals (CLS, FID, LCP)
- Track page load times

### 2. Supabase Monitoring

Check Supabase Dashboard:
- Database → Logs: Query performance
- Auth → Users: Signup trends
- Reports: API usage, storage

### 3. OpenAI Usage Monitoring

Track in OpenAI Dashboard:
- Usage → View usage
- Set spending limits
- Monitor token consumption
- Check model performance

### 4. Error Tracking (Recommended)

#### Setup Sentry

```bash
npm install @sentry/react @sentry/tracing
```

```typescript
// src/main.tsx
import * as Sentry from "@sentry/react";
import { BrowserTracing } from "@sentry/tracing";

Sentry.init({
  dsn: import.meta.env.VITE_SENTRY_DSN,
  integrations: [new BrowserTracing()],
  tracesSampleRate: 1.0,
  environment: import.meta.env.VITE_APP_ENV
});
```

### 5. Uptime Monitoring

Use services like:
- **UptimeRobot** (free): https://uptimerobot.com
- **Pingdom**
- **StatusCake**

Configure alerts for:
- Downtime (>5 minutes)
- Slow response (>3 seconds)
- SSL certificate expiration

### 6. Daily Checklist

- [ ] Check error rates (< 1%)
- [ ] Monitor API response times (< 500ms)
- [ ] Verify daily plan generation ran
- [ ] Check OpenAI costs
- [ ] Review user signups
- [ ] Check Supabase database size

---

## Rollback Procedures

### Quick Rollback (Vercel)

If deployment has critical bugs:

1. **Via Vercel Dashboard**
   - Go to Deployments
   - Find previous working deployment
   - Click "..." → "Promote to Production"
   - Confirm

2. **Via CLI**
   ```bash
   vercel rollback https://your-app-<hash>.vercel.app
   ```

### Database Rollback

If migration causes issues:

1. **Restore from Backup**
   ```bash
   # Via Supabase Dashboard
   # Database → Backups → Restore
   ```

2. **Revert Migration**
   ```sql
   -- Create down migration
   -- Reverse changes from up migration
   DROP TABLE IF EXISTS new_table;
   ALTER TABLE existing_table DROP COLUMN new_column;
   ```

### Emergency Procedures

#### Total Outage

1. Check Vercel status page
2. Check Supabase status page
3. Review recent deployments
4. Check error logs
5. Rollback if needed
6. Notify users (if >15 min downtime)

#### Database Issues

1. Check Supabase logs
2. Verify RLS policies
3. Check query performance
4. Scale database if needed (Supabase dashboard)

#### AI Service Down

1. Check OpenAI status
2. Implement fallback responses
3. Cache recent AI responses
4. Use default twin personalities

---

## Scaling Considerations

### Frontend (Vercel)

- Vercel auto-scales
- No manual intervention needed
- Supports millions of requests

### Database (Supabase)

Current plan limits:
- Free tier: 500MB database, 2GB bandwidth
- Pro tier ($25/mo): 8GB database, 50GB bandwidth

Upgrade when:
- Database >70% full
- API requests >80% of limit

### OpenAI API

Monitor costs daily:
- Set monthly budget ($50 recommended for MVP)
- Enable email alerts at 80%
- Implement caching to reduce calls

---

## Security Best Practices

### Production Checklist

- [ ] HTTPS enforced (automatic with Vercel)
- [ ] Environment variables secured
- [ ] API keys rotated regularly
- [ ] RLS policies tested
- [ ] Input sanitization implemented
- [ ] Rate limiting active
- [ ] CORS configured properly
- [ ] Security headers set

### Security Headers

Add to `vercel.json`:

```json
{
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-XSS-Protection",
          "value": "1; mode=block"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    }
  ]
}
```

---

## Backup Strategy

### Database Backups

Supabase automatic backups:
- Daily backups (retained 7 days) - Free tier
- Point-in-time recovery - Pro tier

Manual backup:

```bash
# Export database
supabase db dump -f backup.sql

# Import database
supabase db push --file backup.sql
```

### Code Backups

- Git repository (primary)
- Vercel deployments (secondary)
- Regular commits to GitHub

---

## Support & Troubleshooting

### Common Issues

#### Build Fails on Vercel

```bash
# Check build logs
# Common fixes:
1. Clear Vercel cache: Settings → Clear Build Cache
2. Check package.json versions
3. Verify environment variables
4. Test build locally: npm run build
```

#### Database Connection Fails

```bash
# Verify environment variables
# Check Supabase status
# Test connection:
curl https://wnuniejsnkwupgchfryc.supabase.co/rest/v1/
```

#### OpenAI API Errors

```bash
# Check API key validity
# Monitor rate limits
# Implement exponential backoff
# Use fallback responses
```

---

## Deployment Checklist

### Pre-Deploy
- [ ] Code reviewed and approved
- [ ] Tests passing
- [ ] Build succeeds locally
- [ ] Environment variables ready
- [ ] Database migrations prepared
- [ ] Backup created

### Deploy
- [ ] Push to GitHub
- [ ] Vercel auto-deploys
- [ ] Monitor build logs
- [ ] Run database migrations
- [ ] Verify deployment URL

### Post-Deploy
- [ ] Run smoke tests
- [ ] Check error monitoring
- [ ] Test critical user flows
- [ ] Monitor performance
- [ ] Update documentation
- [ ] Notify team

---

## Useful Commands

```bash
# Build production locally
npm run build

# Preview production build
npm run preview

# Deploy to Vercel
vercel --prod

# View Vercel logs
vercel logs

# Check deployment status
vercel ls

# Rollback deployment
vercel rollback [deployment-url]

# Supabase commands
supabase db push          # Run migrations
supabase db pull          # Fetch remote schema
supabase db reset         # Reset local database
supabase migration list   # List migrations
```

---

## Additional Resources

- **Vercel Docs**: https://vercel.com/docs
- **Supabase Docs**: https://supabase.com/docs
- **OpenAI API Docs**: https://platform.openai.com/docs
- **React Docs**: https://react.dev
- **Vite Docs**: https://vitejs.dev

---

**Last Updated**: January 17, 2025
**Version**: 1.0.0
