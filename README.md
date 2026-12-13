# Chat App

A real-time one-to-one chat application built with the MERN stack and Socket.IO. Users sign up, log in, pick someone from the sidebar and exchange messages instantly, with online-status indicators and a notification sound for incoming messages.

## Features

- **Authentication**: sign up, log in and log out using JWTs stored in an `httpOnly` cookie. Passwords are hashed with bcrypt.
- **Real-time messaging**: new messages are pushed to the receiver over Socket.IO without a page refresh.
- **Online status**: the sidebar shows which users are currently connected.
- **Conversation history**: messages are stored in MongoDB and loaded when you open a conversation.
- **User search**: find a user in the sidebar by name (at least 3 characters).
- **Auto-generated avatars**: each user gets a profile picture from [DiceBear](https://www.dicebear.com/) based on their username.
- **Notifications**: incoming messages play a sound and briefly shake in the chat window.
- **Protected routes**: unauthenticated users are redirected to the login page, and API routes are guarded by middleware.

## Tech Stack

| Layer     | Technologies |
|-----------|--------------|
| Frontend  | React 19, Vite, React Router, Zustand, Tailwind CSS, daisyUI, react-hot-toast, react-icons, socket.io-client |
| Backend   | Node.js, Express, Mongoose, Socket.IO, jsonwebtoken, bcryptjs, cookie-parser, dotenv |
| Database  | MongoDB |

## Project Structure

```
chat-app-yt/
├── backend/
│   ├── controllers/      # auth, message and user request handlers
│   ├── lib/db.js         # MongoDB connection
│   ├── middleware/       # protectRoute (JWT verification)
│   ├── models/           # User, Message, Conversation schemas
│   ├── routes/           # /api/auth, /api/messages, /api/users
│   ├── socket/socket.js  # Express app, HTTP server and Socket.IO setup
│   ├── utils/            # generateToken (JWT + cookie)
│   └── server.js         # entry point; also serves frontend/dist
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/   # messages/, sidebar/, skeletons/
│       ├── context/      # AuthContext, SocketContext
│       ├── hooks/        # useLogin, useSignUp, useLogout, useGetConversations,
│       │                 # useGetMessage, useSendMessage, useListenMessages
│       ├── pages/        # home, login, signup
│       ├── utils/        # emojis, extractTime
│       └── zustand/      # selected conversation and messages store
├── package.json          # backend dependencies and root scripts
└── .env                  # environment variables (not committed)
```

## Getting Started

### Prerequisites

- Node.js 18 or later and npm
- A MongoDB database (local or MongoDB Atlas)

### 1. Clone and install

```bash
git clone <repository-url>
cd chat-app-yt
npm install                  # backend dependencies
npm install --prefix frontend
```

### 2. Configure environment variables

Create a `.env` file in the **project root** (not inside `backend/`):

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

| Variable      | Description |
|---------------|-------------|
| `PORT`        | Port the Express server listens on (default `5000`) |
| `MONGODB_URI` | MongoDB connection string |
| `JWT_SECRET`  | Secret used to sign JSON Web Tokens |
| `NODE_ENV`    | Set to `development` locally so the auth cookie isn't marked `secure` |

### 3. Run in development

Start the backend (with nodemon) from the project root:

```bash
npm run server
```

In another terminal, start the Vite dev server:

```bash
cd frontend
npm run dev
```

The frontend runs at http://localhost:3000. Vite forwards `/api` requests to the backend at http://localhost:5000.

> **Note:** `frontend/src/context/SocketContext.jsx` currently connects to the deployed Render URL. For local development, change it to `http://localhost:5000`. The Socket.IO server in `backend/socket/socket.js` accepts connections from `http://localhost:3000`.

### 4. Build and run for production

```bash
npm run build   # installs all dependencies and builds frontend/dist
npm start       # starts the server, which also serves the built frontend
```

In production, Express serves the React build from `frontend/dist` and returns `index.html` for any route that isn't an API route, so client-side routing still works.

## API Reference

All routes are prefixed with `/api`. Routes marked 🔒 need a valid `jwt` cookie.

### Auth: `/api/auth`

| Method | Endpoint  | Body | Description |
|--------|-----------|------|-------------|
| POST   | `/signup` | `fullName, username, password, confirmPassword, gender` (`male`/`female`) | Create an account and set the auth cookie |
| POST   | `/login`  | `username, password` | Log in and set the auth cookie |
| POST   | `/logout` | none | Clear the auth cookie |

### Users: `/api/users`

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET 🔒 | `/`      | List all users except the logged-in user (for the sidebar) |

### Messages: `/api/messages`

| Method  | Endpoint     | Body      | Description |
|---------|--------------|-----------|-------------|
| GET 🔒  | `/:id`       | none      | Get the conversation's messages with user `:id` |
| POST 🔒 | `/send/:id`  | `message` | Send a message to user `:id` |

## Socket Events

| Event            | Direction        | Payload | Purpose |
|------------------|------------------|---------|---------|
| `connection`     | client → server  | `query.userId` | Registers the user's socket ID |
| `getOnlineUsers` | server → clients | array of user IDs | Broadcast whenever someone connects or disconnects |
| `newMsg`         | server → receiver | message document | Delivers a newly sent message in real time |

## Data Models

- **User**: `fullName`, `username` (unique), `password` (hashed, min 6 chars), `gender`, `profilePic`, timestamps
- **Message**: `senderId`, `receiverId`, `message`, timestamps
- **Conversation**: `participants` (User IDs), `messages` (Message IDs), timestamps

## Scripts

| Location  | Command           | Description |
|-----------|-------------------|-------------|
| root      | `npm run server`  | Start the backend with nodemon |
| root      | `npm start`       | Start the backend with node |
| root      | `npm run build`   | Install all dependencies and build the frontend |
| frontend  | `npm run dev`     | Start the Vite dev server on port 3000 |
| frontend  | `npm run build`   | Build the frontend into `frontend/dist` |
| frontend  | `npm run lint`    | Run ESLint |
| frontend  | `npm run preview` | Preview the production build |
