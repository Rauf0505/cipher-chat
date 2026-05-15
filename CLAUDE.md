# SecureChat Project Context

> ⚠️ Project Status: Empty - needs to be built from scratch
> Current files: CLAUDE.md only

---

## Quick Start

1. **Create backend folder** → set up Express + PostgreSQL
2. **Create frontend folder** → set up Next.js
3. **Set up database** → run SQL schema
4. **Run and test** → verify encryption works

## Project Overview

SecureChat is a lightweight web-based secure messaging application developed for an Information Security course project.

The application allows users to:
- register and log in,
- send text messages,
- store encrypted messages securely in the database,
- automatically decrypt messages when displayed.

The project demonstrates practical implementation of classical cryptography concepts in a modern web application.

This is an educational project only and NOT a production-level messaging system.

---

# Main Goal

The primary goal is to demonstrate:
- encryption and decryption,
- secure database storage,
- backend security implementation,
- relational database usage.

Messages must always be encrypted before database storage.

---

# Core Features

## Authentication
- User signup
- User login
- Password hashing using bcrypt

## Messaging
- One-to-one chat
- Send and receive messages

## Security
- Automatic message encryption
- Automatic message decryption
- Store only encrypted messages in database

---

# Encryption System

## Selected Encryption Technique
Vigenère Cipher

The encryption and decryption process must happen automatically in the backend server.

Users should NOT manually encrypt or decrypt messages.

---

# Encryption Workflow

User sends message
→ Backend encrypts message
→ PostgreSQL stores encrypted text
→ Backend decrypts message during retrieval
→ Receiver sees original message

---

# Tech Stack

## Frontend
- Next.js (React framework)
- CSS Modules / Tailwind CSS

## Backend
- Node.js
- Express.js
- Next.js API Routes (optional)

## Database
- Supabase (cloud PostgreSQL with REST API)

## Security
- Vigenère Cipher
- bcrypt password hashing

---

# Database Design (Supabase)

## Users Table

Fields:
- id (UUID, primary key)
- name (TEXT)
- email (TEXT, unique)
- password (TEXT)
- created_at (TIMESTAMP)

## Messages Table

Fields:
- id (UUID, primary key)
- sender_id (UUID, references users.id)
- receiver_id (UUID, references users.id)
- encrypted_message (TEXT)
- created_at (TIMESTAMP)

Relationships:
- One user can send many messages
- One user can receive many messages

---

# Project Constraints

IMPORTANT:

This is a lightweight educational project.

DO NOT:
- add enterprise-level architecture,
- add microservices,
- add Kubernetes,
- add Docker complexity,
- add WebRTC,
- add voice/video calling,
- add file sharing,
- add advanced end-to-end encryption.

Keep the system simple, clean, and beginner friendly.

---

# UI Requirements

The UI should:
- be simple and clean,
- use minimal modern styling,
- focus on functionality instead of advanced design.

Pages required:
- Login Page
- Signup Page
- Chat Page

---

# Backend Rules

- Use Express.js or Next.js API Routes
- Keep code modular
- Separate routes/controllers
- Create dedicated encryption module
- Use PostgreSQL relational structure
- Comment important functions clearly

---

# Security Rules

- Never store plain text passwords
- Never store plain text messages
- All messages must be encrypted before insertion into database
- Decryption should occur only during retrieval

---

# Suggested Folder Structure

securechat/
│
├── frontend/ (Next.js)
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.js (Home/Login)
│   │   │   ├── signup/page.js
│   │   │   ├── chat/page.js
│   │   │   └── layout.js
│   │   ├── components/
│   │   │   ├── LoginForm.jsx
│   │   │   ├── SignupForm.jsx
│   │   │   ├── ChatWindow.jsx
│   │   │   └── UserList.jsx
│   │   └── styles/
│   │       └── globals.css
│   ├── package.json
│   └── next.config.js
│
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── encryption/
│   ├── database/
│   └── config/
│
├── CLAUDE.md
└── package.json

---

# Development Priorities

Priority Order:
1. Supabase setup (create project, get keys)
2. Authentication system
3. Chat system
4. Encryption module
5. Message storage
6. UI improvements

---

# Expected Output

The final system should:
- allow secure login,
- allow sending messages,
- store encrypted data,
- decrypt messages correctly,
- demonstrate Information Security concepts clearly.

---

# Setup Commands

## Backend Setup
```bash
npm init -y
npm install express @supabase/supabase-js bcrypt express-session dotenv cors
```

## Frontend Setup (Next.js)
```bash
cd frontend
npx create-next-app@latest . --javascript --eslint --no-tailwind --src-dir --app --import-alias "@/*"
npm install axios js-cookie
```

## Environment Variables
Create `.env` in root:
```env
# Supabase (get from https://supabase.com)
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_KEY=your_supabase_service_role_key

# Session
SESSION_SECRET=your_secret_key
PORT=3000
```

## Run Project
```bash
# Terminal 1 - Backend
node backend/server.js

# Terminal 2 - Frontend
cd frontend && npm run dev
```

---

---

# Supabase Setup

## 1. Create Account
- Go to https://supabase.com
- Create free account and new project

## 2. Get Credentials
From project Settings → API:
- **Project URL** → `SUPABASE_URL`
- **anon public key** → `SUPABASE_ANON_KEY`
- **service_role key** → `SUPABASE_SERVICE_KEY` (for backend only)

## 3. Create Tables
Run in Supabase SQL Editor:
```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  password TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Messages table
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sender_id UUID REFERENCES users(id),
  receiver_id UUID REFERENCES users(id),
  encrypted_message TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Enable RLS (Row Level Security)
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
```

## 4. API Usage
```javascript
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)

// Example: Get all users
const { data } = await supabase.from('users').select('*')

// Example: Insert message
await supabase.from('messages').insert({
  sender_id: userId,
  receiver_id: receiverId,
  encrypted_message: '...'
})
```

---

# API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Create new user |
| POST | /api/auth/login | Authenticate user |
| POST | /api/auth/logout | Destroy session |
| GET | /api/users | Get all users (exclude self) |
| GET | /api/messages/:userId | Get chat history |
| POST | /api/messages | Send encrypted message |

---

# How to Work With Claude

When asking for help, provide:

1. **What you want to do** — "I want to add user authentication"
2. **What you've tried** — "I tried using JWT but it didn't work"
3. **Where you're stuck** — "The login form shows a 400 error"
4. **Which file/line** — "server.js line 45"

Good examples:
- "Create a LoginForm component in frontend/src/components/"
- "Fix the bcrypt error in backend/controllers/auth.js"
- "Add error handling to the message API route"

Avoid:
- "Fix my code" (too vague)
- "Do everything for me" (no learning intent)

---

# Notes For AI Assistant

When generating code:
- prefer simplicity over complexity,
- use beginner-friendly implementations,
- avoid unnecessary dependencies,
- maintain clean readable code,
- follow relational database best practices,
- keep explanations concise and practical.
- Use Next.js App Router structure (Next.js 13+)
- Use React hooks (useState, useEffect, useContext)
- Consider using axios or fetch for API calls
- Keep components modular and reusable

<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->
