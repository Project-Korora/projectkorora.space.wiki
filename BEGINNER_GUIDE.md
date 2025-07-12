# Project Kororā – Beginner Onboarding Guide

## Table of Contents

- [Project Kororā – Beginner Onboarding Guide](#project-kororā--beginner-onboarding-guide)
  - [Table of Contents](#table-of-contents)
  - [1. Prerequisites](#1-prerequisites)
    - [Using `nvm` (optional but handy)](#using-nvm-optional-but-handy)
  - [2. Clone the Repository](#2-clone-the-repository)
  - [3. Install Dependencies \& Run the App](#3-install-dependencies--run-the-app)
    - [Common npm Scripts](#common-npm-scripts)
  - [4. Project Tour](#4-project-tour)
    - [How Routing Works (Next.js App Router)](#how-routing-works-nextjs-app-router)
    - [Component Conventions](#component-conventions)
  - [5. Tailwind CSS Crash Course](#5-tailwind-css-crash-course)
    - [Using Design Tokens (`globals.css`)](#using-design-tokens-globalscss)
      - [How to apply tokens in JSX/Tailwind](#how-to-apply-tokens-in-jsxtailwind)
      - [Mapping tokens in `tailwind.config.ts` (optional)](#mapping-tokens-in-tailwindconfigts-optional)
  - [6. Git Workflow \& Pull Requests](#6-git-workflow--pull-requests)
  - [7. Linting \& Formatting](#7-linting--formatting)
  - [8. Testing (future)](#8-testing-future)
  - [9. Troubleshooting](#9-troubleshooting)
  - [10. Further Learning](#10-further-learning)

Welcome! This guide walks you through setting up the project, understanding its tech stack (Next.js + Tailwind CSS), and adopting the team's workflow. It's written for people who have minimal prior experience with Node.js, React, or Tailwind.


## 2. Clone the Repository

```bash
# Navigate to a directory to store the project
git clone https://github.com/Project-Korora/projectkorora.space.git
cd projectkorora.space
```


## 4. Project Tour

```
projectkorora.space/
├─ src/app/           # Next.js 13+ App Router code
│  ├─ (pages)/        # Route groups (about, contact, etc.)
│  ├─ components/     # Re-usable UI components
│  ├─ globals.css     # Global Tailwind styles (design tokens)
│  └─ layout.tsx      # Root layout (shared across pages)
├─ public/            # Static assets served at /<file>
├─ docs/              # Project documentation (incl. **this file**)
├─ tailwind.config.ts # Tailwind configuration & token mapping
└─ ...
```

### How Routing Works (Next.js App Router)

- Every folder inside `src/app` can be a route.
- A `page.tsx` file inside a folder becomes `/folder` in the URL.
- Shared layouts/helpers live in `src/app/components`.

### Component Conventions

- Use **functional components** with **TypeScript**.
- Co-locate component-specific styles (if any).
- Keep components ≤300 LOC for readability.


## 6. Git Workflow & Pull Requests

For branching, commit conventions, signed commits, and pull-request requirements, refer to the authoritative **[Contributing Guide](CONTRIBUTING.md)**.


## 8. Testing (future)

The project will adopt **Vitest + React Testing Library**. When tests land, run:

```bash
npm test
```


## 10. Further Learning

- **JavaScript** – <https://javascript.info>
- **TypeScript** – <https://www.typescriptlang.org/docs/handbook/intro.html>
- **React** – <https://react.dev/learn>
- **Next.js** – <https://nextjs.org/learn>
- **GitHub Flow** – <https://docs.github.com/en/get-started/quickstart/github-flow>

Welcome aboard, and happy hacking! 🎉
