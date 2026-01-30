# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Flask-based exam practice platform (考古題平台) for practicing past exam questions. The platform supports multiple-choice questions with images, user authentication, exam records, notes, favorites, and Word document export.

## Commands

### Development
```bash
# Install dependencies
pip install -r requirements.txt

# Run development server
python app.py
# Access at http://localhost:5000
```

### Production (Render.com deployment)
```bash
gunicorn wsgi:application
```

### Database
- SQLite locally (`app.db`, auto-created on first run)
- PostgreSQL in production (via `DATABASE_URL` environment variable)
- Flask-Migrate is configured but tables are auto-created on startup via `db.create_all()`

## Architecture

### Configuration
- `config.py`: Database URI, secret key configuration. Auto-converts `postgres://` to `postgresql://` for Render compatibility.
- `wsgi.py`: WSGI entry point for gunicorn

### Database Models (app.py)
- **User**: Username-based auth, linked to exam records, notes, and favorites
- **ExamRecord**: Exam attempts with answers (JSON), confidence levels, score, duration. Supports practice modes (`random`, `wrong_review`) with `question_sources` storing original question locations.
- **Note**: Per-question notes tied to specific exam records (indexed by `exam_record_id` + `question_number`)
- **Favorite**: Bookmarked questions with unique constraint on `(user_id, exam_id, question_number)`

### Exam Data Structure
Questions stored in `questions/{year}/` directories:
- `{year}_1.md`, `{year}_2.md` - Question content in markdown (前80題 and 後80題, 80 questions each)
- `{year}_1_answers.txt`, `{year}_2_answers.txt` - Correct answers (A-E per line, converted to 0-4 index)
- `{year}_d1.md`, `{year}_d2.md` - Subject mapping (one subject per line, maps to question number)
- `image/` - Question images named by question number (e.g., `1.png`, `82.png`)

Question markdown format: `## {number}. {question text}` followed by options `A.`-`E.`

### Key Functions
- `load_exam_content(exam_id)`: Parses markdown question files, builds question objects with options and images
- `calculate_score(exam_id, user_answers)`: Computes score (1.25 points per correct answer, 80 questions = 100 points max)
- `get_subject_mapping(exam_id)`: Loads subject categorization from d1/d2 files for per-subject analytics

### Authentication
- Simple username-based login (no passwords)
- Allowed users stored in `allowed_users.txt` (one username per line)
- Admin access via hardcoded username `admin_107492`

### API Patterns
- JSON APIs prefixed with `/api/`
- Error handling decorator `@handle_errors` wraps routes
- Session-based authentication check at route start

### Main Pages
- `/` - Home (login or main menu)
- `/simulation` - Take a full exam
- `/past_exams` - View exam history
- `/favorites` - View bookmarked questions
- `/exam-detail/<record_id>` - Review a completed exam
- `/score-result/<record_id>` - Score summary after exam submission

### Practice Modes
- **Random practice** (`/api/random-questions`): Select exams and question count, get shuffled questions
- **Wrong review** (`/api/start-wrong-review`): Practice questions previously answered incorrectly

### Admin Features (username: `admin_107492`)
- `/admin/user_stats` - View all users' last exam submissions
- `/admin/exam_list` - List available exams
- `/admin/exam_info/<exam_id>` - View exam content and all user notes

### Export Features
- Word document export at `/export_exam_word/<record_id>` using python-docx

## Environment Variables
- `SECRET_KEY` - Flask session key (defaults to dev key)
- `DATABASE_URL` - PostgreSQL connection string (auto-converts postgres:// to postgresql://)
