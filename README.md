# ClearPath — AI Financial Recovery Platform

An AI-assisted platform that helps users manage loans, understand their financial health, get AI-based debt settlement predictions, and generate professional negotiation letters — powered by Google Gemini.

Demo link: https://clearpath-financial-recovery.onrender.com

## Features

- User registration and login
- Add, update, and delete loan details
- Financial health / debt-to-income analysis dashboard
- AI-based settlement prediction
- AI-generated negotiation letters (with PDF export)
- Settlement history log
- Light/dark theme

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS
- **Backend:** Node.js, Express, TypeScript
- **AI:** Google Gemini API
- **Database:** JSON file store (`db.json`)

## Project Structure

```
server/
    db.ts
    gemini.ts

src/
    components/
        AccessGateway.tsx        (login / register)
        WellnessOverview.tsx     (financial health dashboard)
        DebtPortfolio.tsx        (loan list)
        SettlementForecaster.tsx (AI settlement predictor)
        NegotiationLetterStudio.tsx (AI letter generator)
        SettlementLog.tsx        (negotiation history)
    App.tsx
    main.tsx
    index.css
    types.ts

server.ts
db.json
package.json
render.yaml
```

## Run Locally

```bash
git clone <your-repo-url>
cd clearpath-financial-recovery
npm install
```

Create a `.env` file (use `.env.example` as a template):

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

Start the dev server:

```bash
npm run dev
```

Open **http://localhost:3000**

## Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit - ClearPath"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

## Deploy on Render

1. Push this project to a GitHub repo (steps above).
2. Go to https://render.com and sign in (GitHub login is easiest).
3. Click **New +** → **Web Service** → connect your GitHub repo.
4. Render will detect the included `render.yaml` and pre-fill:
   - Build command: `npm install && npm run build`
   - Start command: `npm start`
5. Add your environment variables when prompted:
   - `GEMINI_API_KEY` = your Gemini API key
   - `APP_URL` = your Render URL (e.g. `https://clearpath-financial-recovery.onrender.com`) — you can add this after the first deploy once Render gives you the URL.
6. Click **Create Web Service**. Render will build and deploy automatically, and redeploy on every future push to `main`.

> Free-tier Render services spin down after inactivity, so the first request after idle time may take ~30-60 seconds to wake up.

## Notes

- The database is a flat JSON file (`db.json`). This is fine for a demo/portfolio project, but data will reset if the Render disk isn't persistent across deploys. For production use, swap in a real database (e.g. Postgres, MongoDB).
- Get a free Gemini API key at https://aistudio.google.com/apikey
