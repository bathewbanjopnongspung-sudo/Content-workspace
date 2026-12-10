# Workspace Management System

Full team workspace built with **React + Vite + Firebase**.

## Features

| Area | Capabilities |
|------|----------------|
| **Auth** | Register → Admin approval → Login · Password change · Roles |
| **Roles** | Admin (3 people), Researcher, Developer, Designer |
| **Projects** | Create projects · Nested folders · Upload / download / delete files |
| **Tasks** | New · In Progress · On Hold · Completed · Due dates · Filters |
| **Calendar** | Month view with tasks on due dates |
| **Notifications** | Approvals, system messages |
| **Admin** | Approve/reject users · Assign roles · View all users |

---

## Setup (5–10 minutes)

### 1. Install

```bash
cd workspace-manager
npm install
```

### 2. Firebase project

1. Open [Firebase Console](https://console.firebase.google.com/) → Create project  
2. **Authentication** → Sign-in method → enable **Email/Password**  
3. **Firestore Database** → Create database (start in **test mode** for first run, then lock down)  
4. **Storage** → Get started  
5. Project Settings → Your apps → Web app → copy config values  

### 3. Environment file

```bash
cp .env.example .env
```

Edit `.env` with your values:

```
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

### 4. Security rules

In Firebase Console:

- **Firestore** → Rules → paste contents of `firestore.rules` → Publish  
- **Storage** → Rules → paste contents of `storage.rules` → Publish  

### 5. Create first Admin

1. Run the app and **Register** your account (any role)  
2. Open **Firestore** → `users` collection → your document  
3. Set:
   - `status` → `approved`
   - `role` → `admin`
4. Refresh the app — you now have full Admin access  

### 6. Run

```bash
npm run dev
```

Open http://localhost:5173

---

## Making more Admins

Only approve users with role **Admin** from the Admin Panel (or edit Firestore). Limit to 3 people as needed for your team.

---

## Project structure

```
src/
├── components/layout/   Sidebar, Layout (auth guards)
├── components/ui/       Button, Input, Card, Badge
├── context/             AuthContext
├── pages/               Login, Register, Dashboard, Projects,
│                        ProjectDetail, Tasks, Calendar,
│                        Notifications, Settings, Admin
├── services/            firebase, projects, tasks, files,
│                        notifications, admin
└── lib/utils.js
```

---

## Production tips

- Switch Firestore/Storage rules from test mode to the provided rules before going live  
- Deploy frontend to Vercel/Netlify (`npm run build`)  
- Optionally add Firebase Cloud Functions for due-date email reminders  
- Create composite indexes only if the console prompts you (this app mostly sorts client-side)

## License

MIT
