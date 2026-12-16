# SO-PT Starter

A starter frontend for SO-PT: an AI-assisted clinical documentation and patient progress workspace for physiotherapists.

## What's included

- Dashboard with sample metrics and recent patients
- Patient list with search
- Add-patient interaction (demo state only)
- Clinical note editor with editable SOAP sections
- Note approval interaction (demo state only)
- Patient progress cards
- Consultation recording modal (visual demo only; no audio capture yet)

## Important

This is a **frontend prototype**. It does not yet include:
- A database or authentication
- Real audio recording or transcription
- OpenAI integration
- Persistent saving
- Production security or clinical validation

All patient names and information are fictional demo data. Do not enter real patient or health information.

## Run locally

You need Node.js 20 or later.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Build check

```bash
npm run build
```

## Push to GitHub

1. Create a new empty repository on GitHub named `so-pt`.
2. In this project folder, run:

```bash
git init
git add .
git commit -m "Initial SO-PT frontend prototype"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/so-pt.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Next milestones

1. Connect Supabase authentication and database.
2. Add patient and session persistence.
3. Add secure audio upload.
4. Add transcription and structured SOAP generation through server-side API routes.
5. Add clinician review, audit history and appropriate privacy/security controls before any real-world pilot.
