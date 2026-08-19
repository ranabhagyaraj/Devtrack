# DevTrack - Issue Tracker API

DevTrack is a lightweight REST API built with Django that demonstrates core Object-Oriented Programming (OOP) principles, custom data validation rules, and file-based data persistence using JSON.

Setup
Environment
We manage our environments with uv to ensure reproducibility, portability, and ease of use.
Install uv here (recommended), or run pip install uv/brew install uv.
You can now run the server or any script in the repo using:

uv run python manage.py runserver

The application will run at http://127.0.0.1:8000/.

Run API Requests
Create a Reporter (POST)
curl -X POST http://127.0.0.1:8000/api/reporters/ -H "Content-Type: application/json" -d '{"id": 1, "name": "Alex Johnson", "email": "alex@example.com", "team": "backend"}'

Fetch Reporters (GET)
curl http://127.0.0.1:8000/api/reporters/

Create an Issue (POST)
curl -X POST http://127.0.0.1:8000/api/issues/ -H "Content-Type: application/json" -d '{"id": 1, "title": "Login button not working on mobile", "description": "Users on iOS 17 cannot tap the login button", "status": "open", "priority": "critical", "reporter_id": 1}'

Filter Open Issues (GET)
curl http://127.0.0.1:8000/api/issues/?status=open

Data Persistence
Upon running POST commands, JSON files storing your records will be created automatically in your root folder:
reporters.json
issues.json

# 1. Create a Reporter (POST - 201 Created)
curl -X POST http://127.0.0.1:8000/api/reporters/ -H "Content-Type: application/json" -d '{"id": 1, "name": "Alex Johnson", "email": "alex@example.com", "team": "backend"}'

# 2. Create a Critical Issue (POST - 201 Created)
curl -X POST http://127.0.0.1:8000/api/issues/ -H "Content-Type: application/json" -d '{"id": 1, "title": "Login button not working on mobile", "description": "Users on iOS 17 cannot tap the login button", "status": "open", "priority": "critical", "reporter_id": 1}'

# 3. Test Validation Error (POST - 400 Bad Request)
curl -X POST http://127.0.0.1:8000/api/issues/ -H "Content-Type: application/json" -d '{"id": 2, "title": "", "description": "Test failure", "status": "open", "priority": "low", "reporter_id": 1}'

# 4. Filter Open Issues (GET - 200 OK)
curl http://127.0.0.1:8000/api/issues/?status=open


