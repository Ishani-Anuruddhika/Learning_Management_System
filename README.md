# EduLanka LMS (full stack)

UI/UX from the supplied EduLanka design.

| Layer | Tech |
|---|---|
| Frontend | Next.js 14 (App Router) + React 18 + TypeScript, original CSS design |


## 3. Frontend
```bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev               # http://localhost:3000
```

## API
| Method | Path | Access |
|---|---|---|
| POST | /api/auth/register, /login, /refresh | public |
| GET | /api/auth/me | user |
| GET | /api/courses, /api/courses/:id | public |
| GET | /api/courses/manage/mine | teacher/admin |
| POST/PUT/DELETE | /api/courses, /api/courses/:id | teacher (owner) / admin |
| POST | /api/courses/:id/lessons | teacher (owner) / admin |
| POST | /api/courses/:id/enroll | user |
| PUT/DELETE | /api/lessons/:id | teacher (owner) / admin |
| POST | /api/lessons/:id/material (multipart `file`) | teacher (owner) / admin |
| GET | /api/lessons/:id/material → signed URL | enrolled student / owner |
| POST | /api/lessons/:id/toggle | enrolled student |
| GET | /api/me/state | user |


