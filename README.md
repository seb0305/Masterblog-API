# Masterblog-API
**Production-ready Flask REST API for Blog Post Management with Interactive Frontend & Swagger UI**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.0%2B-blueviolet)](https://flask.palletsprojects.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-yellow)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
## 🎯 Features

| Feature | Description |
|---------|-------------|
| **CRUD Operations** | Create, read, update, delete blog posts with unique IDs |
| **Sorting Support** | Sort posts by title or content (asc/desc) via query params |
| **Search Functionality** | Search posts by title or content substrings |
| **Interactive UI** | Vanilla JS frontend for adding, listing, deleting posts |
| **Swagger Documentation** | Auto-generated API docs at /api/docs using masterblog.json |
| **CORS Enabled** | Full CORS support for frontend-backend integration |

## 🏗️ Tech Stack

**Backend:** Flask + Flask-CORS + Flask-Swagger-UI  
**Frontend:** Vanilla HTML/CSS/JS (Fetch API, localStorage)  
**Docs:** Swagger UI with custom spec (masterblog.json)  
**Database:** In-memory (extendable to SQLite/PostgreSQL)  
**Deployment:** Ready for Render/Heroku/Vercel

## 🚀 Quick Start

```bash
# Clone & install
git clone <your-repo-url>
cd Masterblog-API
pip install flask flask_cors flask_swagger_ui

# Run backend
python backend_app.py
# Visit http://127.0.0.1:5002/
# API Docs: http://127.0.0.1:5002/api/docs
```

## 🎮 How to Use
1. Start the App

    Run python backend_app.py and open http://127.0.0.1:5002/

2. Via Web UI

    Enter API base URL (e.g., http://127.0.0.1:5002/api) → Load Posts → Add/Delete

3. Via API

    Use Swagger at /api/docs or curl/Postman

Example: Add post

```bash
curl -X POST http://127.0.0.1:5002/api/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"New Post","content":"Hello World"}'
```
## 📋 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/posts` | List posts (?sort=title&direction=desc) |
| POST | `/api/posts` | Create new post |
| PUT | `/api/posts/<id>` | Update post by ID |
| DELETE | `/api/posts/<id>` | Delete post by ID |
| GET | `/api/posts/search` | Search (?title=flask&content=python) |

## 🧠 Core Logic
- In-memory POSTS list with auto-increment IDs

- Validation: Required fields, valid sort/direction

- Search: Case-insensitive substring match

- Errors: 400/404 with JSON messages

## 📊 Project Structure
```text
Masterblog-API/
├── backend_app.py       # Flask API (CRUD, Swagger)
├── frontend_app.py      # Unused/minimal
├── index.html           # Main UI page
├── styles.css           # Modern styling
├── main.js              # Fetch-based CRUD UI
└── masterblog.json      # Swagger spec
```

## 📝 Development
```bash
# Debug mode
python backend_app.py  # Runs on 0.0.0.0:5002 debug=True

# Test endpoints
curl "http://127.0.0.1:5002/api/posts?sort=title&direction=desc"
curl -X POST http://127.0.0.1:5002/api/posts/search?title=first"
```

## 🙌 Contributing
Fork & PR improvements:

- Add DB persistence

- Enhance UI (update/search forms)

- Extend Swagger spec

Test full CRUD cycle via UI/Swagger!

## 📄 License
MIT - Free for all uses!