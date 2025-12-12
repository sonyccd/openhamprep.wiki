# Contributing Guide

We welcome all contributions to the Open Ham Prep project!

## Code Style & Workflow

All contributors should review the full [CONTRIBUTING.md] file in the repository.

| Area | Guidelines |
| :--- | :--- |
| **Language** | Maintain type safety; TypeScript strict mode is enabled. |
| **Styling** | **Always use semantic tokens** (e.g., `bg-background`, `text-foreground`), as defined in the design system. Avoid using direct color values (e.g., `text-white`). |
| **React** | Use functional components with hooks, extract complex logic into custom hooks, and keep components focused on UI. |
| **Data** | Use **TanStack Query** for all data fetching and state management. |
| **Workflow** | Keep changes focused (one feature/fix per PR) and verify your changes on both mobile and desktop views. |
| **Testing** | Write tests for new features. The project uses **Vitest** and **React Testing Library**. |

## Pull Request Process

1.  Fork and clone the repository.
2.  Use descriptive branch names (e.g., `feature/flashcard-shuffle` or `fix/timer-reset-issue`).
3.  Follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) format for your commit messages.
4.  Before submitting, ensure: no TypeScript errors, code follows style guide, and thorough testing (light/dark mode, mobile/desktop).
5.  Fill out the required PR template.

## Content Contributions (Admin Only)

If you have admin access, you can manage content through bulk imports:

| Content Type | Format | Admin Capability |
| :--- | :--- | :--- |
| **Questions** | CSV (requires `id`, `question`, `options`, `correct_answer`, `subelement`, `question_group`) | Bulk import/export, manage questions, and track edit history. |
| **Glossary Terms** | CSV (requires `term`, `definition`) | Bulk import/export, manage terms. |
| **Learning Resources** | Links to videos/articles/tutorials | Add resource links to questions via the admin interface. |