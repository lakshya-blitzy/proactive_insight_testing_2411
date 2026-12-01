# Proactive Insights Testing – 101

Compact FastAPI + SQLite sample shop application for repository scanning and test-generation validation. Demo fixture, not production-ready commerce software.

## Install and run

Requires Python 3.10+.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload
```
Open http://127.0.0.1:8000 (API docs at http://127.0.0.1:8000/docs). `shop.db` is created automatically on first run.
