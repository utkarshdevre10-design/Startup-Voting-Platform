# 🚀 StartupVote — MERN Stack

## Setup

```bash
# Backend
cd server && npm install && npm run dev

# Frontend  
cd client && npm install && npm run dev
```

Update `server/.env` with your MongoDB URI.

## API Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/register | No | Register |
| POST | /api/auth/login | No | Login |
| GET | /api/startups | No | All startups |
| POST | /api/startups | Yes | Submit startup |
| PUT | /api/startups/:id/vote | Yes | Vote/Unvote |
| GET | /api/users | No | All users (People page) |
| GET | /api/users/profile | Yes | My profile |
| PUT | /api/users/profile | Yes | Update profile |
| GET | /api/users/:id | No | Public profile |

## Features
- Auth (JWT + bcrypt)
- Submit & vote on startups
- Leaderboard
- Search & filter
- My Profile (editable)
- **People page** — browse all users like LinkedIn
- **Public profiles** — click any user to view their profile
- Clickable names on startup cards and leaderboard
