# 📡 HealthBhai API Documentation

## Overview

This document provides comprehensive API documentation for the **HealthBhai - AI Lifestyle Twin** application. All endpoints use RESTful conventions and return JSON responses.

**Base URL**:
- Development: `http://localhost:5173/api`
- Production: `https://your-app.vercel.app/api`

**Authentication**: Most endpoints require a valid JWT token from Supabase Auth.

---

## Table of Contents

1. [Authentication](#authentication)
2. [Onboarding](#onboarding)
3. [AI Twin Management](#ai-twin-management)
4. [Daily Operations](#daily-operations)
5. [Habits & Streaks](#habits--streaks)
6. [Chat](#chat)
7. [Weekly Reviews](#weekly-reviews)
8. [User Profile](#user-profile)
9. [Error Responses](#error-responses)

---

## Authentication

### Sign Up with Email

**Endpoint**: `POST /api/auth/signup`

**Description**: Create a new user account with email and password.

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "fullName": "John Doe"
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid-here",
      "email": "user@example.com",
      "fullName": "John Doe"
    },
    "session": {
      "access_token": "jwt-token-here",
      "refresh_token": "refresh-token-here",
      "expires_at": 1234567890
    }
  }
}
```

---

### Sign In with Email

**Endpoint**: `POST /api/auth/login`

**Description**: Authenticate user with email and password.

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "uuid-here",
      "email": "user@example.com",
      "fullName": "John Doe"
    },
    "session": {
      "access_token": "jwt-token-here",
      "refresh_token": "refresh-token-here",
      "expires_at": 1234567890
    }
  }
}
```

---

### Sign In with Google OAuth

**Endpoint**: `POST /api/auth/google`

**Description**: Initiate Google OAuth flow.

**Request Body**:
```json
{
  "redirectTo": "http://localhost:5173/dashboard"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "url": "https://accounts.google.com/o/oauth2/auth?..."
  }
}
```

**Note**: Redirect user to the returned URL. After OAuth, user will be redirected back with session tokens.

---

### Sign Out

**Endpoint**: `POST /api/auth/logout`

**Headers**:
```
Authorization: Bearer <access_token>
```

**Response** (200 OK):
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

### Refresh Token

**Endpoint**: `POST /api/auth/refresh`

**Request Body**:
```json
{
  "refresh_token": "refresh-token-here"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "access_token": "new-jwt-token",
    "refresh_token": "new-refresh-token",
    "expires_at": 1234567890
  }
}
```

---

## Onboarding

### Submit Onboarding Data

**Endpoint**: `POST /api/onboarding/submit`

**Description**: Submit user's lifestyle questionnaire responses (before signup).

**Request Body**:
```json
{
  "sessionId": "temp-session-id",
  "responses": {
    "goal": "Improve sleep quality and reduce stress",
    "sleepRoutine": "Inconsistent, usually 5-6 hours",
    "activityLevel": "Sedentary, desk job",
    "dietHabit": "Irregular meals, lots of processed food",
    "stressLevel": "High, work pressure",
    "screenTime": "8-10 hours daily",
    "waterIntake": "Less than 4 glasses",
    "healthConditions": ["None"],
    "age": 28,
    "gender": "male"
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "sessionId": "temp-session-id",
    "onboardingComplete": true
  }
}
```

---

## AI Twin Management

### Create AI Twin

**Endpoint**: `POST /api/twin/create`

**Description**: Generate AI Health Twin based on onboarding data using GPT-4o Mini.

**Headers**:
```
Content-Type: application/json
X-Session-Id: temp-session-id (if not authenticated yet)
Authorization: Bearer <access_token> (if authenticated)
```

**Request Body**:
```json
{
  "sessionId": "temp-session-id",
  "onboardingData": {
    "goal": "Improve sleep quality",
    "sleepRoutine": "5-6 hours",
    "activityLevel": "Sedentary",
    "dietHabit": "Irregular",
    "stressLevel": "High",
    "screenTime": "8-10 hours",
    "waterIntake": "Low"
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "twin": {
      "personality": {
        "description": "Your Health Twin is a gentle, encouraging companion who understands the challenges of a busy lifestyle. With a focus on gradual improvements, your twin specializes in sleep optimization and stress management.",
        "traits": ["patient", "motivating", "data-driven"],
        "tone": "warm and supportive"
      },
      "welcomeMessage": "Hello! I'm your Health Twin, and I'm here to help you build better habits one small step at a time. Together, we'll focus on improving your sleep and reducing stress. Ready to start?",
      "focusAreas": [
        "Sleep Quality",
        "Stress Management",
        "Hydration"
      ],
      "motivationalQuote": "Small daily improvements are the key to staggering long-term results."
    },
    "sessionId": "temp-session-id"
  }
}
```

---

### Name Your Twin

**Endpoint**: `POST /api/twin/name`

**Description**: Set a custom name for the AI Health Twin.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Request Body**:
```json
{
  "twinName": "Aura",
  "userId": "user-uuid"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "twinName": "Aura",
    "message": "Great! Aura is ready to guide you on your health journey."
  }
}
```

---

### Get Twin Status

**Endpoint**: `GET /api/twin/status`

**Description**: Retrieve current AI Twin level, XP, and stats.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "twinName": "Aura",
    "level": 2,
    "experiencePoints": 450,
    "nextLevelAt": 500,
    "personality": {
      "description": "Your gentle, encouraging companion...",
      "traits": ["patient", "motivating", "data-driven"]
    },
    "focusAreas": ["Sleep Quality", "Stress Management", "Hydration"],
    "achievements": [
      "3-Day Streak",
      "First Week Complete"
    ]
  }
}
```

---

## Daily Operations

### Get Today's Plan

**Endpoint**: `GET /api/daily/plan`

**Description**: Fetch personalized daily tasks for today.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Query Parameters**:
- `date` (optional): ISO date string (defaults to today)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "date": "2025-01-17",
    "tasks": [
      {
        "id": "task-uuid-1",
        "category": "hydration",
        "taskText": "Drink 2 glasses of water before breakfast",
        "taskDescription": "Starting your day hydrated helps kickstart your metabolism and improves focus.",
        "points": 10,
        "isCompleted": false,
        "icon": "💧"
      },
      {
        "id": "task-uuid-2",
        "category": "movement",
        "taskText": "5-minute desk stretches at 11 AM",
        "taskDescription": "Combat desk fatigue with simple stretches. Set a reminder!",
        "points": 15,
        "isCompleted": false,
        "icon": "🏃"
      },
      {
        "id": "task-uuid-3",
        "category": "food",
        "taskText": "Include one serving of green vegetables in lunch",
        "taskDescription": "Add spinach, broccoli, or beans to boost your nutrition.",
        "points": 10,
        "isCompleted": false,
        "icon": "🥗"
      },
      {
        "id": "task-uuid-4",
        "category": "stress",
        "taskText": "3-minute breathing exercise before bed",
        "taskDescription": "Try the 4-7-8 technique: breathe in for 4, hold for 7, out for 8.",
        "points": 15,
        "isCompleted": false,
        "icon": "🧘"
      },
      {
        "id": "task-uuid-5",
        "category": "sleep",
        "taskText": "Put phone away 30 minutes before bedtime",
        "taskDescription": "Reduce blue light exposure to improve sleep quality.",
        "points": 20,
        "isCompleted": false,
        "icon": "😴"
      }
    ],
    "totalTasks": 5,
    "completedTasks": 0,
    "totalPoints": 70,
    "earnedPoints": 0
  }
}
```

---

### Generate New Daily Plan

**Endpoint**: `POST /api/daily/generate`

**Description**: Generate a new daily plan using AI (usually done automatically at midnight).

**Headers**:
```
Authorization: Bearer <access_token>
```

**Request Body**:
```json
{
  "date": "2025-01-18"
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "message": "Daily plan generated successfully",
    "tasksCreated": 5,
    "date": "2025-01-18"
  }
}
```

---

### Complete a Task

**Endpoint**: `POST /api/daily/complete-task`

**Description**: Mark a daily task as completed.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Request Body**:
```json
{
  "taskId": "task-uuid-1"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "taskId": "task-uuid-1",
    "pointsEarned": 10,
    "totalPointsToday": 10,
    "completedAt": "2025-01-17T14:30:00Z",
    "encouragementMessage": "Great start! 💧 Hydration is key to a healthy day.",
    "streakUpdated": false,
    "newBadges": []
  }
}
```

---

### Undo Task Completion

**Endpoint**: `POST /api/daily/uncomplete-task`

**Description**: Mark a task as incomplete (undo completion).

**Headers**:
```
Authorization: Bearer <access_token>
```

**Request Body**:
```json
{
  "taskId": "task-uuid-1"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "taskId": "task-uuid-1",
    "pointsDeducted": 10,
    "totalPointsToday": 0
  }
}
```

---

## Habits & Streaks

### Get Streak Information

**Endpoint**: `GET /api/habits/streak`

**Description**: Retrieve current streak, longest streak, and history.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "currentStreak": 7,
    "longestStreak": 12,
    "perfectDays": 4,
    "totalDaysTracked": 45,
    "streakHistory": [
      {
        "date": "2025-01-17",
        "tasksCompleted": 5,
        "tasksTotal": 5,
        "isPerfectDay": true
      },
      {
        "date": "2025-01-16",
        "tasksCompleted": 4,
        "tasksTotal": 5,
        "isPerfectDay": false
      }
    ],
    "nextMilestone": {
      "days": 14,
      "reward": "Level 3 Twin Evolution"
    }
  }
}
```

---

### Get Habit Tracker

**Endpoint**: `GET /api/habits/tracker`

**Description**: Get detailed habit tracking data with category breakdown.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Query Parameters**:
- `startDate` (optional): ISO date string
- `endDate` (optional): ISO date string
- `category` (optional): food|sleep|movement|stress|hydration

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalTasks": 150,
      "completedTasks": 120,
      "completionRate": 80,
      "currentStreak": 7,
      "perfectDays": 4
    },
    "byCategory": {
      "food": {
        "total": 30,
        "completed": 25,
        "rate": 83.3
      },
      "sleep": {
        "total": 30,
        "completed": 24,
        "rate": 80
      },
      "movement": {
        "total": 30,
        "completed": 22,
        "rate": 73.3
      },
      "stress": {
        "total": 30,
        "completed": 26,
        "rate": 86.7
      },
      "hydration": {
        "total": 30,
        "completed": 23,
        "rate": 76.7
      }
    },
    "recentDays": [
      {
        "date": "2025-01-17",
        "completed": 5,
        "total": 5
      },
      {
        "date": "2025-01-16",
        "completed": 4,
        "total": 5
      }
    ]
  }
}
```

---

### Get Badges

**Endpoint**: `GET /api/habits/badges`

**Description**: Retrieve all earned badges and upcoming badges.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "earnedBadges": [
      {
        "id": "first-flame",
        "name": "First Flame",
        "description": "Complete your first task",
        "icon": "🔥",
        "earnedAt": "2025-01-10T10:00:00Z"
      },
      {
        "id": "3-day-thunder",
        "name": "3-Day Thunder",
        "description": "Maintain a 3-day streak",
        "icon": "⚡",
        "earnedAt": "2025-01-13T23:59:59Z"
      },
      {
        "id": "weekly-star",
        "name": "Weekly Star",
        "description": "Complete all tasks for 7 days",
        "icon": "🌟",
        "earnedAt": "2025-01-17T23:59:59Z"
      }
    ],
    "upcomingBadges": [
      {
        "id": "monthly-champion",
        "name": "Monthly Champion",
        "description": "Maintain a 30-day streak",
        "icon": "🏆",
        "progress": 23.3,
        "daysRemaining": 23
      },
      {
        "id": "hydration-hero",
        "name": "Hydration Hero",
        "description": "Complete 20 hydration tasks",
        "icon": "💧",
        "progress": 65,
        "tasksRemaining": 7
      }
    ],
    "totalBadges": 12,
    "earnedCount": 3
  }
}
```

---

## Chat

### Send Message to AI Twin

**Endpoint**: `POST /api/chat/message`

**Description**: Send a message to the AI Health Twin and get a response.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Request Body**:
```json
{
  "message": "I'm feeling tired today, what should I do?"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "userMessage": {
      "id": "msg-uuid-1",
      "role": "user",
      "content": "I'm feeling tired today, what should I do?",
      "createdAt": "2025-01-17T15:30:00Z"
    },
    "assistantMessage": {
      "id": "msg-uuid-2",
      "role": "assistant",
      "content": "I understand feeling tired can be tough! Let's tackle this together. Here are a few quick wins:\n\n1. **Hydrate**: Drink a glass of water right now - dehydration often causes fatigue.\n2. **Move**: A 5-minute walk or stretch can boost your energy.\n3. **Check your sleep**: Did you complete yesterday's sleep task?\n\nWhich one would you like to try first? 💪",
      "createdAt": "2025-01-17T15:30:05Z"
    }
  }
}
```

---

### Get Chat History

**Endpoint**: `GET /api/chat/history`

**Description**: Retrieve chat conversation history.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Query Parameters**:
- `limit` (optional): Number of messages to return (default: 50)
- `before` (optional): Timestamp for pagination

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "messages": [
      {
        "id": "msg-uuid-1",
        "role": "user",
        "content": "Hello!",
        "createdAt": "2025-01-17T10:00:00Z"
      },
      {
        "id": "msg-uuid-2",
        "role": "assistant",
        "content": "Hi there! How can I help you today?",
        "createdAt": "2025-01-17T10:00:02Z"
      }
    ],
    "totalMessages": 24,
    "hasMore": false
  }
}
```

---

## Weekly Reviews

### Get Weekly Review

**Endpoint**: `GET /api/weekly/review`

**Description**: Get the AI-generated weekly summary and insights.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Query Parameters**:
- `week` (optional): Week number (default: current week)
- `year` (optional): Year (default: current year)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "weekNumber": 3,
    "year": 2025,
    "dateRange": {
      "start": "2025-01-13",
      "end": "2025-01-19"
    },
    "summary": {
      "tasksCompleted": 28,
      "tasksTotal": 35,
      "completionRate": 80,
      "perfectDays": 2,
      "currentStreak": 7
    },
    "aiReview": "What a fantastic week! 🎉 You completed 80% of your tasks and maintained your streak. Your hydration habits have improved significantly - keep it up! I noticed you struggled with evening screen time tasks. Let's work on that next week. Overall, you're making excellent progress!",
    "topPerformingCategories": [
      {
        "category": "hydration",
        "rate": 100,
        "insight": "Perfect hydration week! Your body thanks you."
      },
      {
        "category": "stress",
        "rate": 85.7,
        "insight": "Great stress management with consistent breathing exercises."
      }
    ],
    "areasForImprovement": [
      {
        "category": "sleep",
        "rate": 57.1,
        "recommendation": "Try setting a phone reminder 30 minutes before your target bedtime."
      }
    ],
    "nextWeekFocus": [
      "Improve screen time management before bed",
      "Continue excellent hydration habits",
      "Add one more movement session per day"
    ]
  }
}
```

---

### Generate Weekly Review

**Endpoint**: `POST /api/weekly/generate`

**Description**: Trigger AI generation of weekly review (usually done automatically on Sundays).

**Headers**:
```
Authorization: Bearer <access_token>
```

**Request Body**:
```json
{
  "weekNumber": 3,
  "year": 2025
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "message": "Weekly review generated successfully",
    "weekNumber": 3,
    "year": 2025,
    "reviewId": "review-uuid"
  }
}
```

---

## User Profile

### Get User Profile

**Endpoint**: `GET /api/user/profile`

**Description**: Retrieve complete user profile including onboarding data and stats.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user-uuid",
      "email": "user@example.com",
      "fullName": "John Doe",
      "age": 28,
      "gender": "male",
      "createdAt": "2025-01-10T10:00:00Z"
    },
    "onboarding": {
      "goal": "Improve sleep quality",
      "sleepRoutine": "5-6 hours",
      "activityLevel": "Sedentary",
      "dietHabit": "Irregular",
      "stressLevel": "High",
      "screenTime": "8-10 hours",
      "waterIntake": "Low"
    },
    "twin": {
      "name": "Aura",
      "level": 2,
      "experiencePoints": 450
    },
    "stats": {
      "streakDays": 7,
      "longestStreak": 12,
      "totalTasksCompleted": 120,
      "badgesEarned": 3,
      "weeklyScore": 80
    }
  }
}
```

---

### Update User Profile

**Endpoint**: `PUT /api/user/profile`

**Description**: Update user profile information.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Request Body**:
```json
{
  "fullName": "John Smith",
  "age": 29,
  "goal": "Maintain healthy habits and reduce stress"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "message": "Profile updated successfully",
    "user": {
      "id": "user-uuid",
      "email": "user@example.com",
      "fullName": "John Smith",
      "age": 29,
      "goal": "Maintain healthy habits and reduce stress"
    }
  }
}
```

---

### Get User Statistics

**Endpoint**: `GET /api/user/stats`

**Description**: Detailed user statistics and analytics.

**Headers**:
```
Authorization: Bearer <access_token>
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "overall": {
      "totalDays": 45,
      "tasksCompleted": 180,
      "tasksTotal": 225,
      "completionRate": 80,
      "currentStreak": 7,
      "longestStreak": 12,
      "perfectDays": 12
    },
    "thisWeek": {
      "tasksCompleted": 28,
      "tasksTotal": 35,
      "completionRate": 80
    },
    "thisMonth": {
      "tasksCompleted": 120,
      "tasksTotal": 150,
      "completionRate": 80
    },
    "twinProgress": {
      "level": 2,
      "xp": 450,
      "nextLevelXp": 500,
      "progressPercent": 90
    },
    "badges": {
      "total": 12,
      "earned": 3,
      "inProgress": 4
    }
  }
}
```

---

## Error Responses

All error responses follow this format:

### 400 Bad Request
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data",
    "details": {
      "field": "email",
      "issue": "Invalid email format"
    }
  }
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required. Please log in."
  }
}
```

### 403 Forbidden
```json
{
  "success": false,
  "error": {
    "code": "FORBIDDEN",
    "message": "You don't have permission to access this resource."
  }
}
```

### 404 Not Found
```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "The requested resource was not found."
  }
}
```

### 429 Rate Limit Exceeded
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later.",
    "retryAfter": 60
  }
}
```

### 500 Internal Server Error
```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred. Please try again.",
    "requestId": "req-uuid"
  }
}
```

---

## Rate Limits

### Default Limits
- **Authentication**: 5 requests per minute per IP
- **Chat**: 20 messages per minute per user
- **Daily Plan**: 10 requests per hour per user
- **General API**: 100 requests per minute per user

### Headers
Every response includes rate limit information:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705511400
```

---

## Webhooks (Future)

Webhooks will be available in future versions for:
- Daily plan generated
- Weekly review ready
- Twin level up
- Badge earned
- Streak milestone reached

---

## SDK Support (Planned)

Future SDK support planned for:
- JavaScript/TypeScript
- React Native
- iOS (Swift)
- Android (Kotlin)

---

**Last Updated**: January 17, 2025
**API Version**: 1.0.0
