# RGMS Frontend

Next.js 14 frontend for the **Role & Guard Management System** (MCIT Afghanistan).

## Pages

| Route | Description |
|-------|-------------|
| `/login` | Sign in with username/email + password |
| `/dashboard` | User stats + recent activity feed |
| `/users` | User list with search, role/status filter, toggle active, delete |
| `/users/new` | Register a new user (with profile image upload) |
| `/users/[id]` | Edit user fields + toggle active status |
| `/profile` | View your own profile and update profile image |
| `/activity-log` | Paginated audit log with full filter panel |
| `/backup` | Create / download / restore / delete database backups |

## APIs Used

| Controller | Endpoints |
|-----------|-----------|
| `AccountController` | `POST /api/authenticate`, `POST /api/register`, `GET/PUT /api/profile`, `GET /api/account`, `PUT /api/{id}/toggle-active` |
| `UserController` | `GET /api/users`, `GET /api/user/{id}`, `PATCH /api/user/{id}`, `DELETE /api/users/{id}`, `GET /api/users/count-user-status`, `GET /api/enums/*` |
| `ActivityLogController` | `GET /api/activity-log/all` (paginated with filters) |
| `BackupController` | `GET /api/backup/all`, `GET /api/backup/create`, `GET /api/backup/download/{file}`, `POST /api/backup/restore/{file}`, `DELETE /api/backup/delete/{id}` |

## Setup

### 1. Configure backend URL

```bash
cp .env.local.example .env.local
```

Edit `.env.local`:
```
NEXT_PUBLIC_API_URL=http://localhost:8080
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### 4. Build for production

```bash
npm run build
npm start
```

## Tech Stack

- **Next.js 14** (App Router)
- **TypeScript**
- **Tailwind CSS**
- **Lucide React** (icons)
- JWT stored in `localStorage` under key `rgms_token`

## CORS

Make sure your Spring Boot backend allows `http://localhost:3000`:

```java
// SecurityConfiguration.java — add to your CORS config:
configuration.setAllowedOrigins(List.of("http://localhost:3000"));
```
