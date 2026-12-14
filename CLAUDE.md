# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project context

Starter project for a Claude Code course. It is a React expense tracker that **intentionally** ships with a bug, a poor UI, and messy code, which get fixed during the course. Don't assume existing patterns are the preferred ones.

## Commands

```bash
npm install       # required before the first run (otherwise "vite: command not found")
npm run dev       # Vite dev server at http://localhost:5173
npm run build     # production build to dist/
npm run lint      # ESLint (flat config in eslint.config.js)
npm run preview   # serve the production build
```

There is no test framework or test script set up.

## Architecture

- Plain JavaScript (JSX) on React 19 + Vite 7. No TypeScript, router, state library, or backend.
- `src/main.jsx` mounts `<App />` in `StrictMode`. The whole app lives in a single component, `src/App.jsx`: seed data, form state, filters, derived totals, and all markup.
- State is held only in `useState`, in memory, so added transactions are lost on reload. Totals (income/expenses/balance) and the filtered list are computed on every render from the `transactions` array.
- A transaction looks like `{ id, description, amount, type: "income" | "expense", category, date: "YYYY-MM-DD" }`. Categories are a hard-coded array in `App.jsx`, used by both the add form and the filter.
- Styling: global styles in `src/index.css`, component styles in `src/App.css` (plain CSS, class names referenced directly in `App.jsx`).

## Known issues (intentional, part of the course)

- `amount` is stored as a string (in the seed data and from the form input), so the `reduce` totals concatenate strings instead of adding numbers.
- The "Freelance Work" seed entry has `type: "expense"` even though its category is `salary`.
