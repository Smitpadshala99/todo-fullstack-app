# Full-Stack TODO List Application

Legacy learning project: a full-stack TODO app built with React, Next.js, Express, and MongoDB.

> **Status:** Archived / not maintained. There is no live deployment. The backend API is not running in production, so the old Vercel frontend would not work end-to-end even if it were still online.

## Features

- User authentication (signup, login, logout)
- Create, read, update, and delete TODO items
- Mark TODO items as complete/incomplete
- Responsive design for mobile and desktop

## Tech Stack

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- Axios for API requests
- React Hook Form for form management
- React Hot Toast for notifications

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- JSON Web Tokens (JWT) for authentication
- bcryptjs for password hashing

## Screenshots

![Login Screen](Images/image1.PNG)
![Register Screen](Images/image2.PNG)
![TODO List](Images/image3.PNG)

## Local setup

Requires **Node.js 24.x** and a MongoDB instance.

### Backend

```bash
cd backend
npm install
```

Create `backend/.env`:

```
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```

Start the API (from `backend/`):

```bash
node server.js
```

### Frontend

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project structure

### Backend
```
backend/
├── config/
│   └── db.js
├── controllers/
│   └── todoController.js
├── middleware/
│   └── auth.js
├── models/
│   ├── Todo.js
│   └── User.js
├── routes/
│   └── todoRoutes.js
└── server.js
```

### Frontend
```
frontend/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── providers.tsx
│   ├── components/
│   │   ├── AddTodo.tsx
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   ├── TodoItem.tsx
│   │   └── TodoList.tsx
│   ├── contexts/
│   │   └── AuthContext.tsx
│   ├── lib/
│   │   └── api.ts
│   └── types/
│       └── index.ts
```

## Notes from the original build

- Auth state uses React Context instead of Redux.
- JWT is kept in memory (React state), so a refresh requires logging in again.
- Forms use Zod + React Hook Form.
- Todos are scoped to the authenticated user in MongoDB.

## Contributing

This repo is kept for reference. Feel free to fork it if you want to experiment locally.
