# Open Ham Prep Platform Wiki

Welcome to the official documentation for the **Open Ham Prep** web application. This platform is a modern, open-source tool designed to help users prepare for their FCC Amateur Radio license exams (Technician, General, and Extra class).

---

## 🚀 Application Features (User Guide)

The application provides a comprehensive suite of study tools:

* **Practice Tests:** Simulated exam experience with an optional timer.
* **Random Practice:** Study questions in random order with instant feedback.
* **Study by Topics:** Focus on specific subelements with topic overviews and learning resources.
* **Weak Questions Review:** Target questions you have previously answered incorrectly.
* **Glossary & Flashcards:** Learn key terms, with term mastery tracked via spaced repetition.
* **Progress Tracking:** Dashboard with test readiness metrics, streaks, and weekly goals.
* **Bookmarks:** Save questions for later review and add personal notes.

For more details on how to use each feature, see the [[User Guide: Features & Usage]] page.

## 🛠️ Technical Overview

The application is a modern web app built with a dual-stack architecture:

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | **React 18** (TypeScript), **Vite**, **Tailwind CSS**, `shadcn/ui` | A single-page application (SPA) focused on responsive design. |
| **Backend** | **Supabase** (PostgreSQL, Auth, Edge Functions) | Handles data storage, user authentication, and serverless logic. |
| **Key Pattern** | **Global License Filter** | The test type selector filters all content (questions, progress, etc.) app-wide. |

For more details on the architecture and deployment, see the [[Technical Architecture & Deployment]] page.

## 🤝 Getting Involved

This project is community-driven and relies on contributions!

* **Code Contributions:** Set up your local environment and submit pull requests.
* **Content Contributions:** Admins can bulk import new questions and glossary terms.

Get started immediately by checking out the [[Contributing Guide]] and [[Local Development Setup]] pages.