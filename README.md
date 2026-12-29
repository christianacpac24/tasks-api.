# Tasks API with CI/CD

A small REST API for managing tasks, with an automated pipeline that tests, packages and deploys it.

## Chosen tools

| Purpose | Tool |
|---|---|
| API | Node.js 24 (built-in `http` module, no external packages) |
| Tests | Node.js built-in test runner |
| CI/CD | GitHub Actions |
| Artifact | Docker image |
| Image registry | GitHub Container Registry (GHCR) |
| Deployment target | Render (web service from an existing image) |

## Project structure

    src/server.js               starts the server
    src/app.js                  request handling and errors
    src/routes/tasks.js         HTTP layer
    src/services/taskService.js business logic
    src/config.js               environment variables
    test/unit/                  unit tests
    test/integration/           API tests
    .github/workflows/ci-cd.yml pipeline

## API endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Health check and deployed version |
| GET | `/tasks` | List tasks |
| POST | `/tasks` | Create a task: `{"title":"Study"}` |
| GET | `/tasks/:id` | Get one task |
| PATCH | `/tasks/:id` | Update: `{"done":true}` |
| DELETE | `/tasks/:id` | Delete a task |

Data is kept in memory, so it resets when the service restarts.

## Run locally

    npm test
    npm start        # http://localhost:3000/health

## Pipeline walkthrough

**Push to main → Build → Test → Build Docker image → Push to GHCR → Deploy to Render → Health check**

1. **Trigger:** a push to `main` or `feature/**`, a pull request to `main`, or a manual run.
2. **Build:** checks the source files for syntax errors.
3. **Test:** runs unit tests, then integration tests. Any failure stops the pipeline.
4. **Artifact:** builds the Docker image, smoke tests it, and saves it as `tasks-api-image`.
5. **Gate:** deployment runs only for `main`, and only if the steps above succeeded.
6. **Deploy:** pushes that same tested image to GHCR and calls the Render deploy hook.
7. **Verify:** polls `/health` until it reports the new commit SHA; otherwise the run fails.

## One-time setup

1. Create a GitHub repository and push this project to `main`. The first run will fail at
   "Trigger Render deployment". This is expected, because Render is not set up yet.
2. On GitHub, open your profile → **Packages** → this package → **Package settings**, and set
   visibility to **Public**.
3. On [Render](https://render.com), choose **New → Web Service → Existing Image** and enter
   `ghcr.io/<github-username>/<repository>:latest` (all lowercase).
4. Set the health check path to `/health`.
5. In the Render service **Settings**, copy the **Deploy Hook** URL.
6. In the GitHub repository, go to **Settings → Secrets and variables → Actions**:
   - Secret `RENDER_DEPLOY_HOOK_URL`: the deploy hook URL
   - Variable `APP_URL`: the service URL, for example `https://your-app.onrender.com`
7. Run the pipeline again.

## How to manually trigger the pipeline

Open the repository on GitHub → **Actions** → **CI/CD** → **Run workflow** → select `main` → **Run workflow**.

## Demonstration

1. Open `<APP_URL>/` and show the current message.
2. In `src/app.js`, change `Tasks API is running` to `Tasks API v2 is running`.
3. Commit and push:

       git add . && git commit -m "Update welcome message" && git push

4. Show the run in the **Actions** tab.
5. After it turns green, refresh `<APP_URL>/` to see the new message.
