# Vue 3 + Vite

This template should help get you started developing with Vue 3 in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about IDE Support for Vue in the [Vue Docs Scaling up Guide](https://vuejs.org/guide/scaling-up/tooling.html#ide-support).

SC-26 automation integration test.

## GitHub Repository Management

CaterEase uses GitHub for source code management and collaboration.

- Main branch: `main`
- Feature branches follow the Jira issue key.
- Commits include Jira issue keys for development tracking.
- Pull Requests are used to review and merge code changes.

## Git Branching Workflow

- Use `main` as the primary branch.
- Create a separate branch for each Jira task.
- Include the Jira issue key in the branch name.
- Commit changes with the related Jira issue key.
- Push branches to GitHub for development tracking.

## Backend Architecture

- Backend uses Node.js and Express.js.
- REST API handles client requests.
- Routes organize API endpoints.
- Middleware handles authentication and authorization.
- Database manages user and order data.
## Deployment Setup & Release

- Frontend is deployed using Vercel.
- Backend API is deployed using Vercel.
- Environment variables are configured for production.
- GitHub repository is used as the deployment source.
- Deployment is verified after each release.