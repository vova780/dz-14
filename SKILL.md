---
name: portfolio-landing
description: >
  Use this skill to generate a complete portfolio landing page project for a specific person or project.
  Triggers when the user asks to create, build, or generate a portfolio, landing page, personal site,
  CV-site, or showcase page. Always use this skill when the user mentions "лендінг", "портфоліо",
  "landing page", "portfolio site", "особиста сторінка", "сайт-візитка", or wants to present their
  work/skills online. Generates a full project with files on disk: FastAPI backend + optional Django Admin
  CMS + clean HTML/CSS/JS frontend.
compatibility:
  tools: [bash_tool, create_file, str_replace, present_files]
  python: ">=3.10"
  packages: [fastapi, uvicorn, pydantic, python-multipart, aiofiles, django, djangorestframework]
---

# Portfolio Landing Skill

Generates a **complete, ready-to-run** portfolio landing page project tailored to a specific person or project.

## Stack

| Layer | Technology | Role |
|-------|-----------|------|
| Frontend | HTML5 + CSS3 + Vanilla JS | Single-page landing, animations, contact form |
| Backend | FastAPI | REST API, serves static files, handles form submissions |
| CMS (optional) | Django Admin | GUI to edit portfolio content without code |
| Database | SQLite (default) or Postgres | Stores projects, skills, messages |

---

## Step 0 — Gather Profile Info

Before generating anything, collect from the user (ask if not provided):

**Required:**
- `name` — person's full name
- `role` — job title / profession (e.g. "Full-Stack Developer", "UI/UX Designer")
- `about` — 2–4 sentences about themselves

**Optional but recommended:**
- `skills` — list of technologies/tools (e.g. ["Python", "React", "Docker"])
- `projects` — list of works: `{title, description, url?, image?}`
- `contacts` — email, GitHub, LinkedIn, Telegram
- `color_scheme` — preferred palette or mood ("dark", "light", "minimal", "vibrant")
- `language` — site language (uk/en/ru, default: en)

If user provides minimal info, generate sensible placeholder content and note what to replace.

---

## Step 1 — Plan Project Structure

Generate this layout in `/home/claude/<slug>/` where `slug` = lowercased name with dashes:

```
<slug>/
├── README.md
├── requirements.txt
├── .env.example
│
├── backend/
│   ├── main.py              # FastAPI app entry point
│   ├── config.py            # Settings (env vars)
│   ├── models.py            # Pydantic + DB models
│   ├── database.py          # SQLite/SQLAlchemy setup
│   ├── routers/
│   │   ├── portfolio.py     # GET /api/projects, /api/skills
│   │   └── contact.py       # POST /api/contact
│   └── static/              # Served by FastAPI
│       ├── index.html
│       ├── css/style.css
│       └── js/main.js
│
├── cms/                     # Django Admin (optional, skip if user doesn't want CMS)
│   ├── manage.py
│   ├── cms_project/
│   │   ├── settings.py
│   │   └── urls.py
│   └── portfolio_app/
│       ├── models.py        # Project, Skill, ContactMessage
│       └── admin.py         # Register all models
│
└── docker-compose.yml       # Optional, for easy deploy
```

---

## Step 2 — Generate Files

### 2a. FastAPI Backend (`backend/main.py`)

```python
from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles
from fastapi.responses import FileResponse
from contextlib import asynccontextmanager
from .database import init_db
from .routers import portfolio, contact

@asynccontextmanager
async def lifespan(app: FastAPI):
    init_db()
    yield

app = FastAPI(title="Portfolio API", lifespan=lifespan)

app.include_router(portfolio.router, prefix="/api")
app.include_router(contact.router, prefix="/api")

app.mount("/static", StaticFiles(directory="static"), name="static")

@app.get("/")
async def root():
    return FileResponse("static/index.html")
```

### 2b. Portfolio Router (`backend/routers/portfolio.py`)

Expose hardcoded data from `config.py` OR from DB if Django CMS is enabled:

```python
from fastapi import APIRouter
from ..config import PORTFOLIO_DATA

router = APIRouter()

@router.get("/projects")
async def get_projects():
    return PORTFOLIO_DATA["projects"]

@router.get("/skills")
async def get_skills():
    return PORTFOLIO_DATA["skills"]

@router.get("/profile")
async def get_profile():
    return PORTFOLIO_DATA["profile"]
```

### 2c. Contact Router (`backend/routers/contact.py`)

```python
from fastapi import APIRouter
from pydantic import BaseModel, EmailStr
from ..database import save_message

router = APIRouter()

class ContactForm(BaseModel):
    name: str
    email: EmailStr
    message: str

@router.post("/contact")
async def submit_contact(form: ContactForm):
    save_message(form.dict())
    return {"status": "ok", "message": "Message received!"}
```

### 2d. Config (`backend/config.py`)

Populate with user's actual data collected in Step 0:

```python
PORTFOLIO_DATA = {
    "profile": {
        "name": "<NAME>",
        "role": "<ROLE>",
        "about": "<ABOUT>",
        "email": "<EMAIL>",
        "github": "<GITHUB_URL>",
        "linkedin": "<LINKEDIN_URL>",
    },
    "skills": [
        {"name": "Python", "level": 90},
        # ... from user input
    ],
    "projects": [
        {
            "title": "<PROJECT TITLE>",
            "description": "<DESCRIPTION>",
            "url": "<URL>",
            "tags": ["Python", "FastAPI"],
        },
        # ...
    ]
}
```

---

## Step 3 — Frontend (`backend/static/`)

### HTML Structure (`index.html`)

Always include these sections:
1. **Hero** — name, role, CTA button ("View Work" / "Contact Me")
2. **About** — photo placeholder + bio text
3. **Skills** — animated progress bars or tag cloud
4. **Projects** — card grid with title, description, tags, link
5. **Contact** — form (name, email, message) + social links
6. **Footer** — minimal

Load data dynamically from FastAPI:
```javascript
// In main.js
const [profile, projects, skills] = await Promise.all([
  fetch('/api/profile').then(r => r.json()),
  fetch('/api/projects').then(r => r.json()),
  fetch('/api/skills').then(r => r.json()),
]);
```

### CSS Guidelines

- Use CSS custom properties for theming:
```css
:root {
  --primary: #6C63FF;   /* adapt to user's color_scheme */
  --bg: #0F0F1A;
  --surface: #1A1A2E;
  --text: #E0E0E0;
  --accent: #FF6584;
}
```
- Mobile-first, responsive grid for projects
- Smooth scroll, subtle animations on scroll (Intersection Observer)
- No external CSS frameworks — pure CSS only (unless user asks for Tailwind)

### JS Features

- Fetch data from API and render cards dynamically
- Contact form submit with `fetch()` + success/error feedback
- Smooth scroll navigation
- Active nav highlight on scroll
- Optional: typing animation for hero role text

---

## Step 4 — Django CMS (optional)

Only generate if user wants to edit content from a web GUI without touching code.

### Models (`cms/portfolio_app/models.py`)

```python
from django.db import models

class Project(models.Model):
    title = models.CharField(max_length=200)
    description = models.TextField()
    url = models.URLField(blank=True)
    tags = models.CharField(max_length=300, help_text="Comma-separated")
    order = models.PositiveIntegerField(default=0)
    class Meta: ordering = ['order']

class Skill(models.Model):
    name = models.CharField(max_length=100)
    level = models.PositiveIntegerField(help_text="0-100")

class ContactMessage(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()
    message = models.TextField()
    received_at = models.DateTimeField(auto_now_add=True)
    read = models.BooleanField(default=False)
```

Register all in `admin.py` with `list_display`, `list_filter`, `search_fields`.

When Django CMS is included, update FastAPI portfolio router to query the **same SQLite DB** that Django uses, so both apps share one data source.

---

## Step 5 — README.md

Always generate a clear README with:

```markdown
# <Name>'s Portfolio

## Quick Start

### Without CMS
```bash
pip install -r requirements.txt
cd backend
uvicorn main:app --reload
# Open http://localhost:8000
```

### With Django CMS
```bash
pip install -r requirements.txt
cd cms && python manage.py migrate && python manage.py createsuperuser
python manage.py runserver 8001   # Admin at http://localhost:8001/admin
cd ../backend && uvicorn main:app --reload  # Site at http://localhost:8000
```
```

---

## Step 6 — Output

1. Create all files under `/home/claude/<slug>/`
2. Copy final project to `/mnt/user-data/outputs/<slug>/`
3. Call `present_files` with key files: `README.md`, `backend/static/index.html`, `backend/main.py`
4. Tell the user:
   - How to run locally
   - What to customize (config.py for content, CSS vars for colors)
   - Whether Django CMS was included and why

---

## Quality Checklist

Before presenting files, verify:
- [ ] `index.html` loads data from `/api/*` endpoints (not hardcoded)
- [ ] Contact form calls `POST /api/contact` with error handling
- [ ] CSS has mobile breakpoints (`max-width: 768px`)
- [ ] README has copy-paste ready commands
- [ ] `requirements.txt` lists all packages with pinned major versions
- [ ] `.env.example` documents all env vars
- [ ] Color scheme matches user's preference (or defaults to dark/purple)

---

## Design Inspiration Notes

For color schemes:
- `dark` → bg `#0F0F1A`, primary `#6C63FF` (purple)
- `light` → bg `#FAFAFA`, primary `#2563EB` (blue)
- `minimal` → bg `#FFFFFF`, primary `#000000`, accent `#FF4500`
- `vibrant` → bg `#1A0533`, primary `#FF6B6B`, accent `#4ECDC4`

Hero section should always have a subtle animated gradient or particle effect to feel premium.
