# Runbook Following Agent

Reads a Markdown runbook, runs the safe commands, and stops to ask before the risky ones. Every run is logged and can be exported as a PDF report.

- **Backend:** Python, FastAPI
- **Frontend:** React, Vite, Tailwind CSS

The application is in [`runbook-following-agent/`](runbook-following-agent). Its [README](runbook-following-agent/README.md) covers features, API endpoints and the security rules.

## Run locally

Requirements: Python 3.10+ and Node.js 18+. Use two terminals, both starting from the repository root.

```bash
# Terminal 1: API on http://127.0.0.1:8000
cd runbook-following-agent/backend
pip install -r ../requirements.txt
uvicorn main:app --reload
```

```bash
# Terminal 2: dashboard on http://127.0.0.1:5173
cd runbook-following-agent/frontend
npm install
npm run dev
```

To try it, upload [`sample-maintenance.md`](runbook-following-agent/sample-maintenance.md). It pauses at `rm old.log` and waits for your approval.

> Approved commands really run on the machine hosting the backend. Use a test environment.

A newer version with user accounts and a redesigned interface is in [runbook-following-agent2](https://github.com/Hari-maker-del/runbook-following-agent2).
