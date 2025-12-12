# Technical Architecture & Deployment

## Architecture Overview

The application follows a standard modern web architecture:

* **Frontend (SPA):** Uses React 18, Vite, and is styled with Tailwind CSS and the `shadcn/ui` component library.
* **Backend (BaaS):** Built on Supabase, leveraging PostgreSQL for the database, Supabase Auth for user management (with Row Level Security (RLS) policies for user data protection), and Edge Functions for serverless logic.
* **Data Flow:** Questions are stored in the database, and the system tracks user attempts, practice test results, and glossary term mastery.

## Dual-Deployment Strategy

The project utilizes a dual-deployment architecture to optimize for cost, performance, and SEO.

| Component | Location | Technology | Hosting | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Marketing Site** (`openhamprep.com`) | `/marketing` directory | Static HTML, CSS, JavaScript | **GitHub Pages** (free) | Public-facing pages (home, about, FAQ) |
| **Application** (`app.openhamprep.com`) | Repository Root | React SPA with Vite | **Vercel** (free tier) | The authenticated user application |