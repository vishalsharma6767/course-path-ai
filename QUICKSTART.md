# ⚡ HealthBhai - Quick Start Guide

Get HealthBhai up and running in 5 minutes!

---

## 🚀 Quick Setup

### 1. Install Dependencies

```bash
cd /vercel/sandbox
npm install
```

### 2. Add OpenAI API Key

Edit `.env` and add your OpenAI key:

```bash
# Open .env file
nano .env

# Add this line
VITE_OPENAI_API_KEY=sk-proj-your-key-here
```

Get your key from: https://platform.openai.com/api-keys

### 3. Set Up Database

Go to Supabase Dashboard:
https://supabase.com/dashboard/project/wnuniejsnkwupgchfryc

Navigate to **SQL Editor** and run the migration from:
`docs/SETUP_INSTRUCTIONS.md` (Section: Database Configuration)

Or use the file: `supabase/migrations/20250117000000_healthbhai_schema.sql`

### 4. Start Development Server

```bash
npm run dev
```

Open http://localhost:5173

---

## 📚 Documentation Structure

```
/vercel/sandbox/
├── HEALTHBHAI_README.md          # Complete project overview
├── QUICKSTART.md                 # This file (5-min setup)
└── docs/
    ├── SETUP_INSTRUCTIONS.md     # Detailed setup guide
    ├── API_DOCUMENTATION.md      # All API endpoints
    ├── AI_PROMPTS.md             # AI prompt templates
    └── DEPLOYMENT_GUIDE.md       # Production deployment
```

---

## 🎯 What You're Building

**HealthBhai** is an AI-powered lifestyle health companion that:

1. **Onboards users** with 7-9 lifestyle questions
2. **Generates an AI Health Twin** using GPT-4o Mini
3. **Creates daily personalized tasks** (4-5 micro-habits)
4. **Tracks streaks** with gamification and badges
5. **Provides AI chat** for motivation and guidance
6. **Evolves over time** (Level 1 → Level 4)

---

## 🗺️ User Journey

```
Welcome Screen
    ↓
Onboarding Quiz (7-9 questions)
    ↓
AI Twin Generation (GPT-4o Mini)
    ↓
Twin Reveal + Naming
    ↓
Sign Up (Email or Google)
    ↓
Home Dashboard
    ↓
Daily Tasks → Habit Tracker → Chat → Weekly Review
```

---

## 📂 Project Structure

```
src/
├── pages/
│   └── healthbhai/              # All HealthBhai pages
│       ├── Welcome.tsx
│       ├── Onboarding.tsx
│       ├── TwinReveal.tsx
│       ├── HomeDashboard.tsx
│       └── ...
├── components/
│   └── healthbhai/              # All HealthBhai components
│       ├── AIOrb.tsx
│       ├── TaskCard.tsx
│       └── ...
├── services/
│   ├── openai.service.ts        # OpenAI integration
│   └── healthbhai.service.ts    # Business logic
└── types/
    └── healthbhai.types.ts      # TypeScript types
```

---

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript + Vite
- **UI**: Tailwind CSS + shadcn/ui
- **Routing**: React Router v6
- **State**: TanStack Query
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth + Google OAuth
- **AI**: OpenAI GPT-4o Mini
- **Deployment**: Vercel

---

## 🔧 Available Scripts

```bash
npm run dev          # Start dev server (port 5173)
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

---

## 🎨 Design System

### Colors (Gradient Theme)
- **Mint**: #10B981
- **Blue**: #3B82F6
- **Purple**: #8B5CF6
- **Peach**: #FB923C

### Key Components
- **AI Orb**: Animated gradient orb (center of dashboard)
- **Progress Rings**: Circular task completion indicators
- **Task Cards**: Daily habit cards with categories
- **Bottom Navigation**: Mobile-first navigation (5 tabs)

---

## 🧪 Testing Your Setup

### 1. Check Environment Variables
```bash
cat .env | grep VITE_OPENAI_API_KEY
# Should show your key
```

### 2. Test Supabase Connection
```bash
# Open browser console on http://localhost:5173
# Run:
console.log(import.meta.env.VITE_SUPABASE_URL);
// Should show: https://wnuniejsnkwupgchfryc.supabase.co
```

### 3. Test OpenAI (Optional)
Create `test-openai.mjs`:
```javascript
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: 'your-key-here'
});

const response = await openai.chat.completions.create({
  model: 'gpt-4o-mini',
  messages: [{ role: 'user', content: 'Hello!' }],
  max_tokens: 50
});

console.log(response.choices[0].message.content);
```

Run: `node test-openai.mjs`

---

## 📋 Development Workflow

### Starting a Feature

1. **Check existing code**
   ```bash
   # Find similar components
   find src/pages -name "*.tsx" | grep -i "feature"
   ```

2. **Create new files**
   ```bash
   # Pages
   touch src/pages/healthbhai/YourFeature.tsx

   # Components
   touch src/components/healthbhai/YourComponent.tsx

   # Services
   touch src/services/your-feature.service.ts
   ```

3. **Add route** (in `src/App.tsx`)
   ```typescript
   import YourFeature from "./pages/healthbhai/YourFeature";

   // In routes:
   <Route path="/your-feature" element={<YourFeature />} />
   ```

4. **Test locally**
   ```bash
   npm run dev
   ```

---

## 🐛 Common Issues & Fixes

### Issue: "Module not found"
```bash
rm -rf node_modules package-lock.json
npm install
```

### Issue: Port 5173 in use
```bash
# Kill process on port
lsof -ti:5173 | xargs kill -9

# Or use different port
npm run dev -- --port 3000
```

### Issue: Supabase connection error
- Check `.env` file has correct keys
- Verify Supabase project is active
- Check RLS policies are enabled

### Issue: Build fails
```bash
# Clear cache
rm -rf dist .vite

# Try build with debug
npm run build -- --debug
```

---

## 🎓 Learning Resources

### Essential Reading
1. **HEALTHBHAI_README.md** - Full project overview
2. **docs/SETUP_INSTRUCTIONS.md** - Detailed setup
3. **docs/API_DOCUMENTATION.md** - All endpoints
4. **docs/AI_PROMPTS.md** - AI prompt templates

### External Docs
- React: https://react.dev
- TypeScript: https://www.typescriptlang.org/docs
- Tailwind CSS: https://tailwindcss.com/docs
- Supabase: https://supabase.com/docs
- OpenAI: https://platform.openai.com/docs

---

## 🚦 Next Steps

### Immediate (MVP)
1. [ ] Complete onboarding flow
2. [ ] Implement AI Twin creation
3. [ ] Build home dashboard
4. [ ] Add daily task system
5. [ ] Create chat interface

### Short-term (Week 2-3)
6. [ ] Implement streak tracking
7. [ ] Add weekly reviews
8. [ ] Build habit tracker
9. [ ] Add badges system
10. [ ] Implement Twin evolution

### Medium-term (Month 2)
11. [ ] Push notifications
12. [ ] Social features
13. [ ] Advanced analytics
14. [ ] Mobile app (React Native)

---

## 💡 Pro Tips

1. **Use shadcn/ui components**: Already installed, documented at https://ui.shadcn.com
2. **Mobile-first design**: Test on mobile viewport first
3. **TypeScript strict mode**: Embrace type safety
4. **Component reusability**: Build generic components
5. **AI prompt testing**: Test prompts in OpenAI Playground first
6. **Error boundaries**: Add error handling everywhere
7. **Loading states**: Always show loading feedback
8. **Optimistic updates**: Update UI before API confirms

---

## 📞 Getting Help

1. **Check documentation** in `/docs`
2. **Review error logs** in browser console
3. **Check Supabase logs** in dashboard
4. **Search the codebase** for similar patterns
5. **Create GitHub issue** with:
   - What you tried
   - Error message
   - Steps to reproduce

---

## ✅ Pre-Launch Checklist

### Before showing to users:
- [ ] All core features work
- [ ] Mobile responsive
- [ ] Error handling in place
- [ ] Loading states everywhere
- [ ] Auth flow tested
- [ ] Database migrations run
- [ ] Environment variables set
- [ ] OpenAI key valid
- [ ] Privacy policy added
- [ ] Terms of service added

---

## 🎉 You're Ready!

You now have:
- ✅ Development environment set up
- ✅ Dependencies installed
- ✅ Database configured
- ✅ OpenAI integrated
- ✅ Documentation to guide you

**Start building**: Open http://localhost:5173 and start coding!

---

**Need detailed setup?** → Read `docs/SETUP_INSTRUCTIONS.md`

**Need API docs?** → Read `docs/API_DOCUMENTATION.md`

**Ready to deploy?** → Read `docs/DEPLOYMENT_GUIDE.md`

**Last Updated**: January 17, 2025
