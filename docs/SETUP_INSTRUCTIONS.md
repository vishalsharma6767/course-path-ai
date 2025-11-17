# 🚀 HealthBhai MVP - Complete Setup Instructions

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Initial Setup](#initial-setup)
3. [Database Configuration](#database-configuration)
4. [OpenAI Integration](#openai-integration)
5. [Authentication Setup](#authentication-setup)
6. [Running the Application](#running-the-application)
7. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Software
- **Node.js**: Version 18 or higher (v22 is available in your sandbox)
- **Package Manager**: npm, yarn, or bun
- **Git**: For version control
- **Code Editor**: VS Code recommended

### Required Accounts
1. **Supabase Account** (Already configured)
   - Project ID: `wnuniejsnkwupgchfryc`
   - URL: `https://wnuniejsnkwupgchfryc.supabase.co`

2. **OpenAI Account** (Need to set up)
   - Sign up at: https://platform.openai.com
   - Billing must be enabled
   - Access to GPT-4o Mini model

3. **Google Cloud Console** (For OAuth - Optional)
   - Required for Google Sign-In
   - Set up at: https://console.cloud.google.com

---

## Initial Setup

### Step 1: Verify Node.js Installation
```bash
node --version
# Should show v18.x.x or higher
```

### Step 2: Install Dependencies
```bash
# Navigate to project directory
cd /vercel/sandbox

# Install all dependencies
npm install

# This will install:
# - React 18.3.1
# - TypeScript 5.8.3
# - Vite 5.4.19
# - Supabase JS 2.57.4
# - TanStack Query 5.83.0
# - React Router 6.30.1
# - shadcn/ui components
# - And all other dependencies
```

### Step 3: Add OpenAI Package
```bash
# Install OpenAI SDK
npm install openai

# Install Framer Motion for animations
npm install framer-motion

# Install additional utilities
npm install date-fns uuid nanoid
npm install -D @types/uuid
```

### Step 4: Environment Variables
```bash
# The .env file already exists with Supabase config
# Add OpenAI API key to it

# Edit .env file
nano .env
```

Add this line to your `.env` file:
```env
# OpenAI Configuration
VITE_OPENAI_API_KEY=sk-proj-your-actual-openai-api-key-here

# Optional: OpenAI model configuration
VITE_OPENAI_MODEL=gpt-4o-mini
VITE_OPENAI_MAX_TOKENS=1000
VITE_OPENAI_TEMPERATURE=0.7
```

Your complete `.env` should look like:
```env
VITE_SUPABASE_PROJECT_ID="wnuniejsnkwupgchfryc"
VITE_SUPABASE_PUBLISHABLE_KEY="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
VITE_SUPABASE_URL="https://wnuniejsnkwupgchfryc.supabase.co"
VITE_GEN_API_KEY=AIzaSyCMdTYHa9ykbpqSA01SLS_Vobqlhc3_W6E

# Add these new lines
VITE_OPENAI_API_KEY=sk-proj-your-key-here
VITE_OPENAI_MODEL=gpt-4o-mini
```

---

## Database Configuration

### Step 1: Access Supabase Dashboard
1. Go to: https://supabase.com/dashboard
2. Navigate to your project: `wnuniejsnkwupgchfryc`
3. Click on "SQL Editor" in the left sidebar

### Step 2: Create HealthBhai Schema
Copy and execute the following SQL migration:

```sql
-- HealthBhai Database Schema
-- Run this in Supabase SQL Editor

-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Users table (extends Supabase auth.users)
CREATE TABLE IF NOT EXISTS healthbhai_users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  auth_user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  age INTEGER,
  gender TEXT,

  -- Onboarding data
  goal TEXT,
  sleep_routine TEXT,
  activity_level TEXT,
  diet_habit TEXT,
  stress_level TEXT,
  screen_time TEXT,
  water_intake TEXT,
  health_conditions TEXT[],

  -- AI Twin data
  twin_name TEXT,
  twin_personality JSONB,
  twin_level INTEGER DEFAULT 1,
  twin_experience_points INTEGER DEFAULT 0,

  -- Gamification
  streak_days INTEGER DEFAULT 0,
  longest_streak INTEGER DEFAULT 0,
  total_tasks_completed INTEGER DEFAULT 0,
  badges_earned TEXT[] DEFAULT '{}',
  weekly_score INTEGER DEFAULT 0,

  -- Timestamps
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Daily tasks table
CREATE TABLE IF NOT EXISTS healthbhai_daily_tasks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES healthbhai_users(id) ON DELETE CASCADE,
  date DATE NOT NULL DEFAULT CURRENT_DATE,
  category TEXT NOT NULL, -- food|sleep|movement|stress|hydration
  task_text TEXT NOT NULL,
  task_description TEXT,
  is_completed BOOLEAN DEFAULT FALSE,
  completed_at TIMESTAMP WITH TIME ZONE,
  points INTEGER DEFAULT 10,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Weekly plans table
CREATE TABLE IF NOT EXISTS healthbhai_weekly_plans (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES healthbhai_users(id) ON DELETE CASCADE,
  week_number INTEGER NOT NULL,
  year INTEGER NOT NULL,
  focus_areas TEXT[],
  ai_summary TEXT,
  goals_achieved INTEGER DEFAULT 0,
  total_goals INTEGER DEFAULT 0,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Chat messages table
CREATE TABLE IF NOT EXISTS healthbhai_chat_messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES healthbhai_users(id) ON DELETE CASCADE,
  role TEXT NOT NULL, -- user|assistant
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Habit streaks table
CREATE TABLE IF NOT EXISTS healthbhai_habit_streaks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES healthbhai_users(id) ON DELETE CASCADE,
  date DATE NOT NULL UNIQUE,
  tasks_completed INTEGER DEFAULT 0,
  tasks_total INTEGER DEFAULT 5,
  is_perfect_day BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create indexes for better performance
CREATE INDEX idx_daily_tasks_user_date ON healthbhai_daily_tasks(user_id, date);
CREATE INDEX idx_chat_messages_user ON healthbhai_chat_messages(user_id, created_at DESC);
CREATE INDEX idx_habit_streaks_user_date ON healthbhai_habit_streaks(user_id, date);
CREATE INDEX idx_weekly_plans_user ON healthbhai_weekly_plans(user_id, year, week_number);

-- Row Level Security (RLS) Policies
ALTER TABLE healthbhai_users ENABLE ROW LEVEL SECURITY;
ALTER TABLE healthbhai_daily_tasks ENABLE ROW LEVEL SECURITY;
ALTER TABLE healthbhai_weekly_plans ENABLE ROW LEVEL SECURITY;
ALTER TABLE healthbhai_chat_messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE healthbhai_habit_streaks ENABLE ROW LEVEL SECURITY;

-- Users can only access their own data
CREATE POLICY "Users can view own data" ON healthbhai_users
  FOR SELECT USING (auth.uid() = auth_user_id);

CREATE POLICY "Users can update own data" ON healthbhai_users
  FOR UPDATE USING (auth.uid() = auth_user_id);

CREATE POLICY "Users can insert own data" ON healthbhai_users
  FOR INSERT WITH CHECK (auth.uid() = auth_user_id);

-- Daily tasks policies
CREATE POLICY "Users can view own tasks" ON healthbhai_daily_tasks
  FOR SELECT USING (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

CREATE POLICY "Users can create own tasks" ON healthbhai_daily_tasks
  FOR INSERT WITH CHECK (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

CREATE POLICY "Users can update own tasks" ON healthbhai_daily_tasks
  FOR UPDATE USING (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

-- Chat messages policies
CREATE POLICY "Users can view own messages" ON healthbhai_chat_messages
  FOR SELECT USING (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

CREATE POLICY "Users can create own messages" ON healthbhai_chat_messages
  FOR INSERT WITH CHECK (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

-- Habit streaks policies
CREATE POLICY "Users can view own streaks" ON healthbhai_habit_streaks
  FOR SELECT USING (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

CREATE POLICY "Users can manage own streaks" ON healthbhai_habit_streaks
  FOR ALL USING (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

-- Weekly plans policies
CREATE POLICY "Users can view own plans" ON healthbhai_weekly_plans
  FOR SELECT USING (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

CREATE POLICY "Users can create own plans" ON healthbhai_weekly_plans
  FOR INSERT WITH CHECK (
    user_id IN (SELECT id FROM healthbhai_users WHERE auth_user_id = auth.uid())
  );

-- Function to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger to auto-update updated_at
CREATE TRIGGER update_healthbhai_users_updated_at
  BEFORE UPDATE ON healthbhai_users
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

-- Function to calculate streak
CREATE OR REPLACE FUNCTION calculate_user_streak(p_user_id UUID)
RETURNS INTEGER AS $$
DECLARE
  v_streak INTEGER := 0;
  v_date DATE := CURRENT_DATE;
BEGIN
  -- Count consecutive days with completed tasks
  LOOP
    IF EXISTS (
      SELECT 1 FROM healthbhai_habit_streaks
      WHERE user_id = p_user_id
        AND date = v_date
        AND tasks_completed >= 3
    ) THEN
      v_streak := v_streak + 1;
      v_date := v_date - INTERVAL '1 day';
    ELSE
      EXIT;
    END IF;
  END LOOP;

  RETURN v_streak;
END;
$$ LANGUAGE plpgsql;

-- Success message
DO $$
BEGIN
  RAISE NOTICE 'HealthBhai schema created successfully!';
END $$;
```

### Step 3: Verify Tables Created
```sql
-- Run this query to verify all tables exist
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_name LIKE 'healthbhai_%'
ORDER BY table_name;
```

You should see:
- healthbhai_chat_messages
- healthbhai_daily_tasks
- healthbhai_habit_streaks
- healthbhai_users
- healthbhai_weekly_plans

---

## OpenAI Integration

### Step 1: Get OpenAI API Key

1. Go to: https://platform.openai.com/api-keys
2. Click "Create new secret key"
3. Name it: "HealthBhai-MVP"
4. Copy the key (starts with `sk-proj-...`)
5. Add to `.env` file as shown above

### Step 2: Verify GPT-4o Mini Access

```bash
# Test OpenAI connection (create a test file)
cat > test-openai.mjs << 'EOF'
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: process.env.VITE_OPENAI_API_KEY || 'your-key-here'
});

async function testConnection() {
  try {
    const response = await openai.chat.completions.create({
      model: 'gpt-4o-mini',
      messages: [
        { role: 'system', content: 'You are HealthBhai, a friendly AI health companion.' },
        { role: 'user', content: 'Say hello!' }
      ],
      max_tokens: 50
    });

    console.log('✅ OpenAI Connected Successfully!');
    console.log('Response:', response.choices[0].message.content);
  } catch (error) {
    console.error('❌ OpenAI Connection Failed:', error.message);
  }
}

testConnection();
EOF

# Run the test
VITE_OPENAI_API_KEY=sk-your-key-here node test-openai.mjs

# Clean up
rm test-openai.mjs
```

### Step 3: Configure Rate Limits

In your OpenAI dashboard:
1. Go to "Usage" → "Limits"
2. Set a monthly budget (recommend $20 for MVP)
3. Enable email alerts at 80% usage

---

## Authentication Setup

### Step 1: Configure Supabase Auth

1. Go to Supabase Dashboard → Authentication → Settings
2. Enable email confirmations:
   - ✅ Enable email confirmations
   - Confirm email template: Use default or customize
3. Set Site URL:
   - Development: `http://localhost:5173`
   - Production: `https://your-app.vercel.app`
4. Redirect URLs:
   - Add: `http://localhost:5173/**`
   - Add: `https://your-app.vercel.app/**`

### Step 2: Setup Google OAuth (Optional)

1. **Create Google OAuth Client**:
   - Go to: https://console.cloud.google.com
   - Create new project or select existing
   - Enable "Google+ API"
   - Go to "Credentials" → "Create Credentials" → "OAuth client ID"
   - Application type: Web application
   - Name: "HealthBhai"
   - Authorized redirect URIs:
     - Add: `https://wnuniejsnkwupgchfryc.supabase.co/auth/v1/callback`

2. **Configure in Supabase**:
   - Go to Supabase → Authentication → Providers
   - Find "Google"
   - Toggle "Enable"
   - Add Client ID and Client Secret from Google Console
   - Save

### Step 3: Test Authentication

```bash
# Start dev server
npm run dev

# Navigate to http://localhost:5173
# Try signing up with email
# Check Supabase → Authentication → Users to verify
```

---

## Running the Application

### Development Mode

```bash
# Start the development server
npm run dev

# Server will start on http://localhost:5173
# Hot module replacement (HMR) enabled
```

### Build for Production

```bash
# Create optimized production build
npm run build

# Output will be in /dist directory
# Preview the build
npm run preview
```

### Run Tests (when implemented)

```bash
# Run unit tests
npm run test

# Run E2E tests
npm run test:e2e

# Coverage report
npm run test:coverage
```

---

## Project Structure After Setup

```
/vercel/sandbox/
├── src/
│   ├── pages/
│   │   └── healthbhai/           # All HealthBhai pages
│   ├── components/
│   │   └── healthbhai/           # All HealthBhai components
│   ├── services/
│   │   ├── openai.service.ts     # OpenAI integration
│   │   ├── healthbhai.service.ts # Business logic
│   │   └── supabase.service.ts   # Database operations
│   ├── hooks/
│   │   ├── useHealthTwin.ts
│   │   ├── useDailyPlan.ts
│   │   └── useHabitStreak.ts
│   ├── types/
│   │   └── healthbhai.types.ts   # TypeScript definitions
│   └── lib/
│       ├── constants.ts
│       └── utils.ts
├── supabase/
│   └── migrations/
│       └── 20250117000000_healthbhai_schema.sql
├── docs/
│   ├── SETUP_INSTRUCTIONS.md     # This file
│   ├── API_DOCUMENTATION.md
│   └── DATABASE_SCHEMA.md
├── .env                          # Environment variables
├── .env.example                  # Template
├── HEALTHBHAI_README.md         # Main documentation
└── package.json
```

---

## Troubleshooting

### Issue 1: "Module not found" Errors

**Problem**: Import errors after installing packages

**Solution**:
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Restart dev server
npm run dev
```

### Issue 2: Supabase Connection Failed

**Problem**: Cannot connect to Supabase

**Solution**:
```bash
# Verify environment variables
cat .env | grep SUPABASE

# Test connection
node -e "
const { createClient } = require('@supabase/supabase-js');
const supabase = createClient(
  process.env.VITE_SUPABASE_URL,
  process.env.VITE_SUPABASE_PUBLISHABLE_KEY
);
console.log('Supabase client created:', !!supabase);
"
```

### Issue 3: OpenAI API Rate Limit

**Problem**: "Rate limit exceeded" error

**Solution**:
- Check your OpenAI dashboard for usage
- Implement request caching
- Add exponential backoff retry logic
- Use smaller max_tokens values

### Issue 4: TypeScript Errors

**Problem**: Type errors in IDE

**Solution**:
```bash
# Ensure TypeScript is properly installed
npm install -D typescript @types/node @types/react @types/react-dom

# Regenerate type definitions
npm run build -- --mode development
```

### Issue 5: Vite Port Already in Use

**Problem**: Port 5173 is already taken

**Solution**:
```bash
# Kill process on port 5173
lsof -ti:5173 | xargs kill -9

# Or specify different port
npm run dev -- --port 3000
```

### Issue 6: Database RLS Errors

**Problem**: "Row level security policy violation"

**Solution**:
1. Check if user is authenticated
2. Verify RLS policies are created
3. Test with Supabase SQL editor:
```sql
-- Test as authenticated user
SELECT * FROM healthbhai_users LIMIT 1;
```

### Issue 7: Build Fails

**Problem**: Production build errors

**Solution**:
```bash
# Clean build cache
rm -rf dist .vite

# Build with debug info
npm run build -- --debug

# Check for console.log statements (should be removed in production)
grep -r "console.log" src/
```

---

## Verification Checklist

After completing setup, verify these:

- [ ] `npm run dev` starts without errors
- [ ] http://localhost:5173 loads successfully
- [ ] `.env` file has all required variables
- [ ] Supabase tables are created
- [ ] OpenAI API key is valid and working
- [ ] Can sign up with email
- [ ] Can log in after signup
- [ ] Database RLS policies are active
- [ ] TypeScript compilation succeeds
- [ ] No console errors in browser

---

## Next Steps

After completing setup:

1. **Read the main documentation**: `HEALTHBHAI_README.md`
2. **Review the API documentation**: `docs/API_DOCUMENTATION.md`
3. **Start building features**:
   - Begin with onboarding flow
   - Then AI Twin creation
   - Then daily plan system
4. **Test thoroughly** on mobile viewport
5. **Deploy to Vercel** when ready

---

## Getting Help

If you encounter issues:

1. Check this troubleshooting section
2. Review Supabase logs in dashboard
3. Check browser console for errors
4. Review Network tab for API errors
5. Open a GitHub issue with:
   - Error message
   - Steps to reproduce
   - Environment details

---

## Additional Resources

- **Supabase Docs**: https://supabase.com/docs
- **OpenAI API Docs**: https://platform.openai.com/docs
- **Vite Docs**: https://vitejs.dev
- **React Router**: https://reactrouter.com
- **TanStack Query**: https://tanstack.com/query

---

**Setup completed?** 🎉 Start building by running:
```bash
npm run dev
```

Then open http://localhost:5173 and begin coding!

---

**Last Updated**: January 17, 2025
**Version**: 1.0.0
