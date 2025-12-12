# Local Development Setup

The recommended method for local development is running the full stack, including a local Supabase instance, using Docker. This requires no access to a hosted Supabase project.

## Prerequisites

* **Node.js 18+**
* **Docker Desktop** (must be running)
* **Git**
* **npm** or **bun**

## Quick Start (Recommended)

1.  Clone the repository and navigate into the directory:
    ```bash
    git clone [https://github.com/sonyccd/openhamprep.git](https://github.com/sonyccd/openhamprep.git)
    cd openhamprep
    npm install
    ```

2.  Start the entire stack, including the local database (Supabase) and the development server, using one command:
    ```bash
    npm run dev:full
    ```

3.  The app will be available at `http://localhost:8080`.

## Development Environment Tools

The local setup provides several important endpoints:

* **Application:** `http://localhost:8080`
* **Supabase Studio (Database GUI):** `http://localhost:54323` (Use this to view/edit tables, run SQL, and manage authentication)
* **Inbucket (Email Testing):** `http://localhost:54324` (All emails sent by the local Auth server appear here)

## Important Development Commands

| Command | Description |
| :--- | :--- |
| `npm run dev:full` | Starts local Supabase and the development server. |
| `npm run supabase:start` | Starts local Supabase services only. |
| `npm run supabase:stop` | Stops local Supabase (preserves data). |
| `npm run supabase:reset` | Resets the database (wipes all data, reapplies migrations/seed). |
| `npm test` | Run tests locally (uses Vitest). |
| `npm run test:local` | Runs tests specifically against the local Supabase instance. |