# Task Management API

**Shakil Khan · ShakilKhan11265** — AI Developer & SaaS Builder, Jessore, Bangladesh
WhatsApp: 01748444840 · SmartLekha AI: https://smartlekha-ai.vercel.app

Node.js + Express REST API — JWT auth সহ নিজের task create, read, update, delete করা যায়।

## চালানো
```bash
npm install
cp .env.example .env   # JWT_SECRET নিজের লম্বা random secret দাও, chat/GitHub-এ দিও না
npm start              # http://localhost:3000
npm test               # 15টা automated test
```

## Endpoints
| Method | Path | কাজ |
|---|---|---|
| POST | `/api/auth/register` | নাম, email, password দিয়ে account + token |
| POST | `/api/auth/login` | Login + JWT token |
| GET | `/api/auth/me` | নিজের profile (token লাগবে) |
| GET | `/api/tasks?status=done&priority=high&search=learn` | Task list + filter/search |
| POST | `/api/tasks` | নতুন task (`title` আবশ্যক) |
| GET | `/api/tasks/:id` | একটা task |
| PUT/PATCH | `/api/tasks/:id` | Task update |
| DELETE | `/api/tasks/:id` | Task delete |
| GET | `/health` | Server ঠিক আছে কিনা |

Task fields: `title`, `description`, `status` (todo/in-progress/done), `priority` (low/medium/high), `dueDate`.
Auth: header-এ `Authorization: Bearer <token>` পাঠাতে হয়। প্রত্যেকে শুধু নিজের task দেখতে/বদলাতে পারে।

## উদাহরণ
```bash
curl -X POST localhost:3000/api/auth/register -H "Content-Type: application/json" \
  -d '{"name":"Shakil","email":"you@example.com","password":"secret123"}'
curl -X POST localhost:3000/api/tasks -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" -d '{"title":"Learn Express","priority":"high"}'
```

## Skills যা দেখায়
REST API design, JWT authentication, password hashing (scrypt), input validation, owner-scoped CRUD, filtering/search, automated API tests.

## সীমাবদ্ধতা (সৎভাবে)
Data এখন memory-তে থাকে — server restart হলে মুছে যাবে। Production-এর জন্য PostgreSQL/Neon database যোগ করতে হবে (Workspace backend-এ সেটা ইতিমধ্যে আছে)।

## GitHub-এ presentation
Repo name: `task-management-api` · Description: "REST API with JWT auth and task CRUD — Node.js, Express" · Topics: nodejs, express, rest-api, jwt, crud
