# Polling-App
Polling App with Role Management and Charts
Project Title & Description

Polling App with Role Management and Charts

This is a web-based application that allows administrators to create and manage polls, while users can vote and comment on them. Poll results will be displayed in real time using charts.

Who it’s for:

Event organizers who want quick audience feedback

Teams making group decisions

Teachers conducting class polls

Communities running discussions

Why it matters:
Traditional polling apps either lack role management, comments, or real-time charts. This project combines those features into a single tool, with room to expand into notifications and sharing.

🛠️ Tech Stack

Frontend: Next.js (React framework)

Backend: Next.js API routes

Database: PostgreSQL with Prisma ORM

Authentication: NextAuth.js

UI Styling: Tailwind CSS + shadcn/ui

Charts: Recharts

Testing: Jest + React Testing Library

Deployment: Vercel

🧠 AI Integration Strategy
Code Generation

Scaffold Prisma schema for User, Poll, Vote, and Comment.

Generate API routes for poll creation, voting, and result fetching.

Use AI to build reusable React components (poll forms, charts, comments).

AI will suggest refactoring options for cleaner, modular code.

Example Prompt:
“Generate a Prisma schema with User (roles: admin, user), Poll (title, options, closesAt), Vote (userId, pollId, option), and Comment (userId, pollId, text). Include relationships.”

Testing

Use AI to generate Jest unit tests for poll creation and voting logic.

Generate integration tests for the poll lifecycle (create → vote → results).

Request AI to propose edge cases (e.g., duplicate votes, poll expiration).

Example Prompt:
“Write Jest tests for a voting function that ensures a user cannot vote more than once in the same poll.”

Documentation

AI will generate docstrings and inline comments for critical functions.

AI will draft README updates when features are added.

Use AI to generate API endpoint descriptions in markdown.

Auto-generate commit messages and release notes with AI summaries.

Example Prompt:
“Summarize this commit into a concise, professional commit message.”

Context-Aware Techniques

Provide AI with Prisma schema when asking for query/mutation code.

Share API route file trees when asking for integration examples.

Use git diff as input for AI when generating commit messages or release notes.

Copy code snippets into AI for targeted refactoring suggestions.

✅ Deliverables

Public GitHub repository: polling-app-role-charts

README.md with project plan (this file)

Future commits will include:

Working app

Tests

Reflection file documenting AI collaboration
