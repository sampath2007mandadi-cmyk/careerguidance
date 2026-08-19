# Disha — Frontend (deploy to Vercel)

React + Vite. Talks to the backend via `VITE_API_URL`.

## Local dev
```bash
npm install
cp .env.example .env      # set VITE_API_URL=http://localhost:8000
npm run dev                # http://localhost:5173
```

## Deploy to Vercel
1. Push this folder to GitHub (or push the whole monorepo and set Vercel's
   **Root Directory** to `frontend`).
2. [vercel.com](https://vercel.com) → **Add New → Project** → import the repo.
3. Framework preset: **Vite** (auto-detected).
4. Root Directory: `frontend` (if monorepo).
5. Environment variable: `VITE_API_URL` = your backend's public URL
   (e.g. `https://career-guide-api.onrender.com`).
6. Deploy.

`vercel.json` already handles SPA client-side routing (React Router) so
refreshing `/assessment` or `/results` won't 404.

## Folder structure
```
src/
├── main.jsx              React root + BrowserRouter
├── App.jsx               route table
├── index.css             design tokens (colors, type, spacing)
├── lib/api.js            fetch client — the ONLY file that knows the API base URL
├── components/
│   ├── Navbar.jsx
│   ├── RiasecHexagon.jsx  results-page radar chart
│   └── CareerCard.jsx     safe/growth match card, expandable roadmap
└── pages/
    ├── Home.jsx
    ├── Assessment.jsx      15 RIASEC Qs + 10 skill self-ratings
    ├── Results.jsx         matches + feedback capture
    ├── Careers.jsx         browse/search all 923 careers
    └── AdminDashboard.jsx  judge/admin analytics
```

See the backend package for the API this frontend depends on.
