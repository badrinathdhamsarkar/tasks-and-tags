
# Tasks & Tags (FastAPI + Postgres)

A small backend application built with **FastAPI**, **PostgreSQL**, and **SQLAlchemy**.  
Users can create **tasks**, create **tags**, and assign tags to tasks using a simple many-to-many relationship.

This project is being developed using modern **AI-assisted workflows**, including:
- **ChatGPT** for reasoning, debugging, and architecture guidance  
- **GitHub Copilot** for in-editor code generation  
- **Warp** for an AI-enhanced terminal experience  

Deployment and DevOps tools used:
- **Docker** for containerized development  
- **Render** (or Railway) for cloud deployment

---

## 📌 What the App Does

### **Tasks**
Each task has:
- `id`
- `title`
- `description`
- `completed` (boolean)
- `created_at` (timestamp)

Example:
```json
{
  "title": "Schedule doctor appointment",
  "description": "Annual physical checkup",
  "completed": false
}
```

### **Tags**
Each tag has:
- `id`
- `name` (unique)

Examples:
```
Work, Health, Urgent, Home
```

### **Task–Tag Relationship**
Tasks can have **multiple tags**,  
and tags can belong to **multiple tasks**.

This is modeled using a classic **many-to-many** relationship via a junction table.

---

## 🛠 Tech Stack

- Python  
- FastAPI  
- SQLAlchemy  
- Alembic (migrations)  
- PostgreSQL  
- Docker  
- Render (cloud deployment)

---

## 🧩 Planned Features

- CRUD operations for tasks  
- CRUD operations for tags  
- Assign tags to tasks  
- Filter tasks by tag  
- Auto-generated docs using FastAPI  
- Docker-based development environment  
- Deployment to Render  

---

## 🚀 Status

Project setup in progress. More features coming step-by-step.
