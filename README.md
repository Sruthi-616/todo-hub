# Todo Application

## Setup

### Backend
```bash
cd backend
npm install
npm start
```

### Frontend
```bash
cd frontend
npm install
npm start
```

### Database
- Install MongoDB locally
- MongoDB will connect to `mongodb://localhost:27017/todoapp`

## API Endpoints

- `GET /todos` - Fetch all todos
- `POST /todos` - Create new todo
- `PUT /todos/:id` - Update todo completion status
- `DELETE /todos/:id` - Delete todo

## Features

- Add new todos
- Mark todos as complete/incomplete
- Delete todos
- Persistent storage with MongoDB