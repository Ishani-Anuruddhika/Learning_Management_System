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

## 4. Make a teacher
Anyone who registers is a **student**. After registering, run in the SQL Editor:
```sql
update profiles set role = 'teacher'
where id = (select id from auth.users where email = 'you@example.com');
```
Sign in again to see **Teacher studio** (create courses, add lessons, upload PDFs/videos to Supabase Storage).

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

## Deploy notes
- Frontend → Vercel (set `NEXT_PUBLIC_API_URL`). Backend → Render/Railway (set env vars, `FRONTEND_URL` = your Vercel URL).
- Never expose `SUPABASE_SERVICE_ROLE_KEY` to the frontend.
