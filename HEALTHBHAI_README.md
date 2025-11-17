# 🏥 HealthBhai - AI Lifestyle Health Twin MVP

## 📋 Project Overview

**HealthBhai** is an AI-powered Lifestyle Health Twin application that helps Indian users prevent lifestyle diseases through personalized daily habits, micro-tasks, and continuous AI-driven guidance.

### 🎯 Core Philosophy
Small daily habits → Prevent lifestyle diseases → Healthier, happier life

### ✨ Key Features
- **Smart Onboarding**: 7-9 lifestyle questions to understand user habits
- **AI Health Twin**: Personalized AI companion powered by OpenAI GPT-4o Mini
- **Daily Micro-tasks**: 4-5 personalized actionable tasks
- **Habit Tracking**: Streak system with gamification and badges
- **Twin Evolution**: AI companion grows from Level 1 to Level 4
- **Weekly Reviews**: AI-generated progress summaries
- **Chat Interface**: Real-time conversation with your Health Twin

---

## 🏗️ Technology Stack

### Frontend
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite 5
- **Routing**: React Router v6
- **Styling**: Tailwind CSS 3.4
- **UI Components**: Radix UI + shadcn/ui
- **Animations**: Framer Motion (to be added)
- **State Management**: TanStack Query (React Query)
- **Forms**: React Hook Form + Zod validation

### Backend & Database
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth (Email + Google OAuth)
- **Real-time**: Supabase Realtime subscriptions
- **Storage**: Supabase Storage (for future features)

### AI Integration
- **Model**: OpenAI GPT-4o Mini
- **Use Cases**:
  - Health Twin personality creation
  - Daily plan generation
  - Weekly summaries
  - Chat responses
  - Twin evolution narratives

### Deployment
- **Frontend**: Vercel
- **Database**: Supabase Cloud
- **Environment**: Production + Staging environments

---

## 📁 Project Structure

```
/vercel/sandbox/
├── src/
│   ├── pages/
│   │   ├── healthbhai/
│   │   │   ├── Welcome.tsx              # Landing page
│   │   │   ├── Onboarding.tsx           # 7-9 lifestyle questions
│   │   │   ├── TwinReveal.tsx           # AI Twin creation reveal
│   │   │   ├── TwinNaming.tsx           # Name your AI Twin
│   │   │   ├── SignUp.tsx               # Post-twin signup
│   │   │   ├── HomeDashboard.tsx        # Main dashboard with AI Orb
│   │   │   ├── TodaysPlan.tsx           # Daily tasks view
│   │   │   ├── HabitTracker.tsx         # Streaks & badges
│   │   │   ├── ChatWithTwin.tsx         # AI chat interface
│   │   │   ├── WeeklyReview.tsx         # Weekly summary
│   │   │   └── Profile.tsx              # User settings
│   │   └── ...
│   ├── components/
│   │   ├── healthbhai/
│   │   │   ├── AIOrb.tsx                # Animated AI companion orb
│   │   │   ├── ProgressRing.tsx         # Circular progress indicators
│   │   │   ├── TaskCard.tsx             # Daily task component
│   │   │   ├── StreakBadge.tsx          # Streak visualization
│   │   │   ├── ChatMessage.tsx          # Chat bubble component
│   │   │   ├── BottomNavigation.tsx     # Mobile nav bar
│   │   │   └── TwinEvolutionModal.tsx   # Level-up celebration
│   │   └── ...
│   ├── services/
│   │   ├── openai.service.ts            # OpenAI API integration
│   │   ├── healthbhai.service.ts        # Business logic
│   │   └── supabase.service.ts          # Database operations
│   ├── hooks/
│   │   ├── useHealthTwin.ts             # Twin state management
│   │   ├── useDailyPlan.ts              # Daily tasks hook
│   │   ├── useHabitStreak.ts            # Streak tracking
│   │   └── useAuth.ts                   # Authentication hook
│   ├── types/
│   │   └── healthbhai.types.ts          # TypeScript interfaces
│   └── lib/
│       ├── constants.ts                 # App constants
│       └── utils.ts                     # Utility functions
├── supabase/
│   ├── migrations/
│   │   └── 20250117000000_healthbhai_schema.sql
│   └── functions/
│       ├── create-twin/                 # Edge function for AI Twin
│       ├── generate-daily-plan/         # Daily plan generator
│       └── generate-weekly-review/      # Weekly summary
├── docs/
│   ├── API_DOCUMENTATION.md             # API endpoints guide
│   ├── DATABASE_SCHEMA.md               # Database structure
│   ├── AI_PROMPTS.md                    # OpenAI prompt templates
│   └── DEPLOYMENT_GUIDE.md              # How to deploy
├── .env.example                         # Environment variables template
└── package.json
```

---

## 🗄️ Database Schema

### **Users Table** (`healthbhai_users`)
```sql
- id (UUID, primary key)
- email (TEXT, unique)
- password_hash (TEXT)
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)

-- Profile fields
- full_name (TEXT)
- age (INTEGER)
- gender (TEXT)

-- Onboarding data
- goal (TEXT)                    # primary health goal
- sleep_routine (TEXT)           # sleep habits
- activity_level (TEXT)          # exercise frequency
- diet_habit (TEXT)              # eating patterns
- stress_level (TEXT)            # stress assessment
- screen_time (TEXT)             # daily screen usage
- water_intake (TEXT)            # hydration habits
- health_conditions (TEXT[])     # existing conditions

-- AI Twin data
- twin_name (TEXT)
- twin_personality (JSONB)       # AI-generated personality
- twin_level (INTEGER)           # 1-4 evolution level
- twin_experience_points (INTEGER)

-- Gamification
- streak_days (INTEGER)
- longest_streak (INTEGER)
- total_tasks_completed (INTEGER)
- badges_earned (TEXT[])
- weekly_score (INTEGER)
```

### **Daily Tasks Table** (`healthbhai_daily_tasks`)
```sql
- id (UUID, primary key)
- user_id (UUID, foreign key)
- date (DATE)
- category (TEXT)                # food|sleep|movement|stress|hydration
- task_text (TEXT)
- task_description (TEXT)
- is_completed (BOOLEAN)
- completed_at (TIMESTAMP)
- points (INTEGER)
- created_at (TIMESTAMP)
```

### **Weekly Plans Table** (`healthbhai_weekly_plans`)
```sql
- id (UUID, primary key)
- user_id (UUID, foreign key)
- week_number (INTEGER)
- year (INTEGER)
- focus_areas (TEXT[])
- ai_summary (TEXT)
- goals_achieved (INTEGER)
- total_goals (INTEGER)
- created_at (TIMESTAMP)
```

### **Chat Messages Table** (`healthbhai_chat_messages`)
```sql
- id (UUID, primary key)
- user_id (UUID, foreign key)
- role (TEXT)                    # user|assistant
- content (TEXT)
- created_at (TIMESTAMP)
```

### **Habit Streaks Table** (`healthbhai_habit_streaks`)
```sql
- id (UUID, primary key)
- user_id (UUID, foreign key)
- date (DATE)
- tasks_completed (INTEGER)
- tasks_total (INTEGER)
- is_perfect_day (BOOLEAN)       # all tasks completed
- created_at (TIMESTAMP)
```

---

## 🔐 Authentication Flow

### User Journey
1. **Welcome Screen** → User learns about HealthBhai
2. **Onboarding Quiz** → 7-9 lifestyle questions (no login required)
3. **AI Twin Creation** → Generate personalized Health Twin
4. **Twin Reveal** → Meet your AI companion
5. **Name Your Twin** → Personalize the experience
6. **Sign Up** → Create account (Email or Google)
7. **Home Dashboard** → Start your health journey

### Authentication Methods
- **Email + Password**: Traditional signup with email verification
- **Google OAuth**: One-click social login
- **JWT Tokens**: Secure session management via Supabase

---

## 🤖 AI System Architecture

### OpenAI Integration

**Base System Prompt** (used in all AI calls):
```
You are HealthBhai — an AI lifestyle companion for Indian users.
You guide users in improving food, sleep, stress, movement, and hydration habits.
Be friendly, motivational and short.
Do not provide medical or diagnostic advice.
Always respond in a warm, conversational tone.
Use simple language that's easy to understand.
```

### AI Endpoints

#### 1. `/createTwin` - Generate AI Health Twin
**Purpose**: Create personalized AI companion based on onboarding data

**Input**:
```typescript
{
  goal: string,
  sleepRoutine: string,
  activityLevel: string,
  dietHabit: string,
  stressLevel: string,
  screenTime: string,
  waterIntake: string
}
```

**Prompt Template**:
```
Based on the following user profile, create a unique AI Health Twin personality:
- Goal: {goal}
- Sleep: {sleepRoutine}
- Activity: {activityLevel}
- Diet: {dietHabit}
- Stress: {stressLevel}
- Screen Time: {screenTime}
- Water Intake: {waterIntake}

Generate:
1. A personality description (2-3 sentences)
2. A welcoming introduction message
3. 3 initial focus areas for this user
4. A motivational quote

Format as JSON.
```

#### 2. `/dailyPlan` - Generate Daily Tasks
**Purpose**: Create 4-5 personalized micro-tasks for the day

**Input**:
```typescript
{
  userId: string,
  twinPersonality: object,
  currentStreak: number,
  previousTasks: array
}
```

**Output**: 4-5 tasks across categories:
- 🍽️ Food
- 😴 Sleep
- 🏃 Movement
- 🧘 Stress
- 💧 Hydration

#### 3. `/weeklyReview` - Generate Weekly Summary
**Purpose**: AI-generated progress review and motivation

**Input**:
```typescript
{
  userId: string,
  weekData: {
    tasksCompleted: number,
    totalTasks: number,
    perfectDays: number,
    focusAreas: string[]
  }
}
```

#### 4. `/chatTwin` - Chat Response
**Purpose**: Conversational AI responses

**Input**:
```typescript
{
  userId: string,
  message: string,
  chatHistory: array,
  twinPersonality: object
}
```

#### 5. `/evolveTwin` - Twin Evolution
**Purpose**: Generate evolution narrative when leveling up

**Input**:
```typescript
{
  currentLevel: number,
  newLevel: number,
  achievements: string[]
}
```

---

## 🎨 Design System

### Color Palette (Multicolor Gradient Theme)
```css
--color-mint: #10B981        /* Primary accent */
--color-blue: #3B82F6        /* Secondary accent */
--color-purple: #8B5CF6      /* Tertiary accent */
--color-peach: #FB923C       /* Highlight */

/* Gradients */
--gradient-primary: linear-gradient(135deg, #10B981 0%, #3B82F6 50%, #8B5CF6 100%);
--gradient-orb: radial-gradient(circle, #10B981 0%, #3B82F6 50%, #8B5CF6 100%);
--gradient-card: linear-gradient(180deg, rgba(16,185,129,0.1) 0%, rgba(59,130,246,0.1) 100%);
```

### Typography
- **Headings**: System font stack (SF Pro, Segoe UI, Roboto)
- **Body**: Inter or default system font
- **Sizes**: Mobile-first responsive scaling

### Components Style Guide
- **Cards**: Rounded corners (16px), subtle shadows
- **Buttons**: Gradient backgrounds, smooth hover transitions
- **Inputs**: Clean borders, focus states with gradient
- **AI Orb**: Animated gradient orb with glow effect
- **Progress Rings**: Circular SVG progress indicators

### Mobile-First Design
- Bottom navigation for mobile (5 tabs)
- Desktop: Side navigation
- Breakpoints:
  - Mobile: < 768px
  - Tablet: 768px - 1024px
  - Desktop: > 1024px

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ (Node 22 available in sandbox)
- npm or yarn or bun
- Supabase account
- OpenAI API key (GPT-4o Mini access)

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd vercel/sandbox
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env
```

Edit `.env` and add:
```env
# Supabase (already configured)
VITE_SUPABASE_URL=https://wnuniejsnkwupgchfryc.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
VITE_SUPABASE_PROJECT_ID=wnuniejsnkwupgchfryc

# OpenAI (add this)
VITE_OPENAI_API_KEY=sk-your-openai-api-key

# App Config
VITE_APP_NAME=HealthBhai
VITE_APP_ENV=development
```

4. **Run Supabase migrations**
```bash
# If using Supabase CLI locally
supabase db push

# Or run migrations directly in Supabase dashboard
# Copy content from supabase/migrations/*.sql
```

5. **Start development server**
```bash
npm run dev
```

The app will be available at `http://localhost:5173`

---

## 🔧 Development Workflow

### Running the App
```bash
# Development mode with hot reload
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linter
npm run lint
```

### Adding New Features

1. **Create feature branch**
```bash
git checkout -b feature/your-feature-name
```

2. **Develop with TypeScript**
- Always define types in `src/types/`
- Use React Hook Form for forms
- Implement error boundaries
- Add loading states

3. **Test thoroughly**
- Manual testing on mobile viewport
- Check all user flows
- Test AI responses
- Verify database operations

4. **Commit and push**
```bash
git add .
git commit -m "feat: add your feature description"
git push origin feature/your-feature-name
```

---

## 📚 API Documentation

### REST Endpoints

#### Authentication
```
POST /api/auth/signup
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/google
```

#### Onboarding
```
POST /api/onboarding/submit
POST /api/twin/create
POST /api/twin/name
```

#### Daily Operations
```
GET  /api/daily/plan
POST /api/daily/complete-task
GET  /api/daily/streak
```

#### Habits
```
GET  /api/habits/tracker
POST /api/habits/update
GET  /api/habits/badges
```

#### Chat
```
POST /api/chat/message
GET  /api/chat/history
```

#### Weekly
```
GET  /api/weekly/review
GET  /api/weekly/summary
```

#### Profile
```
GET  /api/user/profile
PUT  /api/user/profile
GET  /api/user/stats
```

**Note**: Detailed API documentation available in `docs/API_DOCUMENTATION.md`

---

## 🎮 Gamification System

### Streak Mechanics
- **Daily Streak**: Complete at least 3/5 tasks
- **Perfect Day**: Complete all 5 tasks
- **Streak Freeze**: Miss one day, -1 streak
- **Recovery**: Get back on track within 48 hours

### AI Twin Evolution Levels

#### Level 1: Awakening (Day 0)
- Just created during onboarding
- Basic personality and guidance
- Orb color: Mint green
- Abilities: Basic daily tasks

#### Level 2: Growing (3-5 day streak)
- More personalized insights
- Orb color: Blue-mint blend
- Abilities: Adaptive task difficulty

#### Level 3: Thriving (14 day streak)
- Deep pattern recognition
- Orb color: Purple-blue blend
- Abilities: Predictive suggestions, weekly planning

#### Level 4: Mastery (30+ day streak)
- Full personalization
- Orb color: Full rainbow gradient
- Abilities: Long-term goal tracking, habit mastery

### Badges System
- 🔥 **First Flame**: Complete first task
- ⚡ **3-Day Thunder**: 3-day streak
- 🌟 **Weekly Star**: Perfect week
- 🏆 **Monthly Champion**: 30-day streak
- 💪 **Movement Master**: 20 movement tasks
- 🥗 **Nutrition Ninja**: 20 food tasks
- 💧 **Hydration Hero**: 20 water tasks
- 😴 **Sleep Sage**: 20 sleep tasks
- 🧘 **Zen Master**: 20 stress tasks

---

## 🧪 Testing Strategy

### Manual Testing Checklist
- [ ] Onboarding flow (all 9 questions)
- [ ] AI Twin generation (< 5 seconds)
- [ ] Twin naming and reveal
- [ ] Signup with email
- [ ] Signup with Google OAuth
- [ ] Login persistence
- [ ] Daily tasks display
- [ ] Task completion (mark as done)
- [ ] Streak calculation
- [ ] Chat functionality
- [ ] Weekly review generation
- [ ] Twin evolution triggers
- [ ] Mobile responsive design
- [ ] Bottom navigation
- [ ] Logout and session clear

### Browser Support
- Chrome/Edge (latest 2 versions)
- Safari (latest 2 versions)
- Firefox (latest 2 versions)
- Mobile Safari (iOS 15+)
- Chrome Mobile (Android 10+)

---

## 📊 Analytics & Monitoring

### Key Metrics to Track
1. **User Engagement**
   - Daily Active Users (DAU)
   - Task completion rate
   - Chat messages per user
   - Average session duration

2. **Health Outcomes**
   - Average streak length
   - Perfect days percentage
   - Category-wise task completion
   - User retention (7-day, 30-day)

3. **AI Performance**
   - AI response time
   - Chat satisfaction
   - Daily plan relevance
   - Twin evolution rate

4. **Technical Metrics**
   - API response time
   - Error rate
   - Database query performance
   - OpenAI API costs

---

## 🚢 Deployment Guide

### Vercel Deployment (Frontend)

1. **Connect to Vercel**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

2. **Configure environment variables in Vercel dashboard**
- Go to Project Settings → Environment Variables
- Add all variables from `.env`

3. **Set build configuration**
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite"
}
```

### Supabase Configuration (Backend)

1. **Database**: Already set up at `wnuniejsnkwupgchfryc.supabase.co`
2. **Run migrations**: Execute SQL from `supabase/migrations/`
3. **Enable Google OAuth**: Supabase → Authentication → Providers → Google
4. **Set up Edge Functions**: Deploy from `supabase/functions/`

### Environment Variables Checklist
```env
# Production
VITE_SUPABASE_URL=https://wnuniejsnkwupgchfryc.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<prod-key>
VITE_OPENAI_API_KEY=<prod-key>
VITE_APP_ENV=production

# Staging
VITE_SUPABASE_URL=<staging-url>
VITE_SUPABASE_PUBLISHABLE_KEY=<staging-key>
VITE_OPENAI_API_KEY=<staging-key>
VITE_APP_ENV=staging
```

---

## 🛡️ Security Best Practices

### Data Protection
- ✅ All passwords hashed with bcrypt
- ✅ JWT tokens with expiration
- ✅ HTTPS only in production
- ✅ Row Level Security (RLS) in Supabase
- ✅ API rate limiting
- ✅ Input validation with Zod
- ✅ XSS protection
- ✅ CSRF tokens

### Environment Variables
- ❌ Never commit `.env` to git
- ✅ Use `.env.example` as template
- ✅ Rotate API keys regularly
- ✅ Use different keys for dev/staging/prod

### User Privacy
- Personal health data encrypted at rest
- GDPR compliant data handling
- User data export functionality
- Account deletion option
- Privacy policy and terms of service

---

## 🤝 Contributing

### Code Style
- **TypeScript**: Strict mode enabled
- **Linting**: ESLint with React rules
- **Formatting**: Prettier (auto-format on save)
- **Naming**:
  - Components: PascalCase
  - Functions: camelCase
  - Constants: UPPER_SNAKE_CASE
  - Files: kebab-case or PascalCase for components

### Git Workflow
1. Create feature branch from `main`
2. Make atomic commits with clear messages
3. Push and create Pull Request
4. Request review
5. Merge after approval

### Commit Convention
```
feat: add new feature
fix: bug fix
docs: documentation update
style: code formatting
refactor: code restructuring
test: add tests
chore: maintenance tasks
```

---

## 📞 Support & Resources

### Documentation
- [Supabase Docs](https://supabase.com/docs)
- [OpenAI API Docs](https://platform.openai.com/docs)
- [React Router Docs](https://reactrouter.com)
- [Tailwind CSS Docs](https://tailwindcss.com)
- [shadcn/ui Docs](https://ui.shadcn.com)

### Getting Help
- **Issues**: Open a GitHub issue
- **Questions**: Use GitHub Discussions
- **Urgent**: Contact the dev team

---

## 🗺️ Roadmap

### Phase 1: MVP (Current)
- ✅ Core onboarding flow
- ✅ AI Twin creation
- ✅ Daily task system
- ✅ Basic habit tracking
- ✅ Chat interface

### Phase 2: Enhancement (Q2 2025)
- [ ] Push notifications
- [ ] Social features (friend streaks)
- [ ] Advanced analytics dashboard
- [ ] Meal photo analysis
- [ ] Sleep quality tracking

### Phase 3: Scale (Q3 2025)
- [ ] iOS native app
- [ ] Android native app
- [ ] Wearable integration
- [ ] Multilingual support
- [ ] Premium features

---

## 📄 License

This project is proprietary and confidential. All rights reserved.

---

## 👥 Team

**Development Team**
- Full-stack Engineering
- AI Architecture
- UI/UX Design
- Mobile Development

**Contact**: [Your contact information]

---

## 🙏 Acknowledgments

- **OpenAI** for GPT-4o Mini API
- **Supabase** for backend infrastructure
- **shadcn/ui** for beautiful UI components
- **Vercel** for seamless deployment

---

**Built with ❤️ for a healthier India**

**Last Updated**: January 17, 2025
**Version**: 1.0.0 (MVP)
