# Real-Time Chat App

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=for-the-badge)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Bulma](https://img.shields.io/badge/Bulma-00D1B2?style=for-the-badge&logo=bulma&logoColor=white)

🔗 **Live demo:** https://chat-app-s4ih.onrender.com

⏳ The server runs on Render's free plan and sleeps after 15 min of inactivity, so the first request may take ~30–60 seconds.

## Introduction

Welcome to Chat App, a full-stack real-time chat built with Node.js, Express, WebSocket and React. Users enter a username, create and manage chat rooms, and exchange messages that appear instantly for everyone in the room. New users see the full message history when they join a room.

## Preview

| Enter your name | Chat room |
| --- | --- |
| ![Enter your name](screenshots/chat-app-registration.webp) | ![Chat room](screenshots/chat-app.webp) |

## Key Features

- **Username:** enter a name once — it is saved in `localStorage`, so the user stays the same after a page reload.
- **Rooms:** create, rename, join and delete rooms.
- **Real-time messages:** new messages appear instantly for everyone in the room, without reloading the page.
- **Message details:** every message has an author, time and text.
- **Message history:** a user who joins a room sees all previous messages in it.
- **Room isolation:** messages are sent only to users who are in the same room.

## How it works

- The **REST API** (`/users`, `/rooms`, `/messages`) handles users, rooms and message history.
- The **WebSocket server** runs on the same HTTP server and port as Express.
- When a user opens a room, the client opens a WebSocket connection and sends the room id, and the server remembers which room this connection belongs to.
- When a new message is saved, the server emits a `newMessage` event (Node.js `EventEmitter`) and sends the message only to the clients in that room.

## Challenges

### Duplicate messages for the sender

In this project I ran into a situation where the sender received their own message twice: once in the HTTP response and once from the WebSocket broadcast, because they are also in the room.

My solution: before adding a message, the client checks if a message with the same `id` is already in the list. If it is, the message is skipped.

### Switching rooms quickly

The next situation: if a user switches rooms quickly, a late response from the previous room could arrive and show its messages in the new room.

I solved it like this: the history request uses an `isActive` flag, so responses from a room that is no longer active are ignored. Every time the room changes, the WebSocket connection is closed and opened again for the new room.

### Renaming a room

Saving a room with its current name returned "Room already exists", because the duplicate check found the same room.

My solution: the server returns an error only if the found room has a different `id`.

## Technologies Used

### Backend

- **Node.js + Express 5:** server and REST API
- **ws:** WebSocket server for real-time messages
- **EventEmitter:** passes new messages from the REST API to the WebSocket server
- **cors, dotenv:** cross-origin requests and environment variables

### Frontend

- **React + TypeScript:** UI and type safety
- **Axios:** HTTP requests to the API
- **WebSocket API:** real-time connection to the server
- **Bulma:** CSS framework for base styles
- **Vite:** bundling and the local development server

### Tools

- **ESLint, Prettier:** code quality and formatting
- **Git & GitHub:** version control
- **Render:** hosting for the server (Web Service) and the client (Static Site)

## Limitations

Rooms and messages are stored in server memory, so they reset when the server restarts or wakes up after sleep. A planned improvement is to store them in PostgreSQL.

## How to run locally

You will need Node.js (LTS) and npm.

1. Clone the repository and install server dependencies:

```bash
git clone https://github.com/Roma-Yamshchikov/chat-app.git
cd chat-app
npm install
```

2. Install client dependencies:

```bash
# you are in chat-app → go to the client folder
cd client
npm install
```

3. Start the server and the client in two terminals:

```bash
# terminal 1: go back to the project root (chat-app) and start the server
cd ..
npm run dev
```

```bash
# terminal 2: open a new terminal in chat-app, go to the client folder and start the client
cd client
npm run dev
```

Open http://localhost:5173
