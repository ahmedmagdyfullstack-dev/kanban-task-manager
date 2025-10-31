# Kanban To-Do List Dashboard

A React-based Kanban task management board with drag-and-drop functionality, real-time updates, and Material UI design.

## Features

- Drag & drop tasks between columns
- CRUD operations (Create, Read, Update, Delete)
- Search functionality
- Task details modal
- Infinite scroll
- Responsive design
- Real-time updates with React Query

## Tech Stack

- **React 19** + **Material UI**
- **Zustand** (state management)
- **React Query** (data fetching)
- **@dnd-kit** (drag & drop)
- **JSON Server** (mock API)

## Quick Setup

1. **Install dependencies:**
```bash
npm install
npm install -g json-server
```

2. **Start the application:**
```bash
npm run dev
```

3. **Access:**
- App: http://localhost:3000
- API: http://localhost:4000

## Available Scripts

```bash
npm start        # React app only
npm run server   # JSON server only
npm run dev      # Both servers
npm run build    # Production build
```

## Usage

- **Create**: Click "+ Add Task"
- **Edit**: Click on any task card
- **Move**: Drag tasks between columns
- **Delete**: Use task menu (⋮)
- **Search**: Type in search bar
