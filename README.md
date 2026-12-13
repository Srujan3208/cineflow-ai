# CineFlow AI — Prompt-to-Video

CineFlow AI is a prompt-to-video application concept with a web frontend and a separate Python rendering worker for long-running video-generation jobs.

## Problem it addresses

Video rendering can be resource-intensive and take longer than a normal web request. CineFlow separates the interactive web experience from background rendering so that long jobs can be processed outside the frontend hosting runtime.

## Main components

- **Web interface:** prompt-to-video user experience.
- **Rendering API:** Python worker responsible for accepting and processing generation jobs.
- **Video pipeline:** rendering and media-processing logic in the worker.
- **Deployment boundary:** frontend can be hosted on Vercel; long-running worker requires a persistent compute service.

## Technology

| Technology | Role |
|---|---|
| HTML, CSS and JavaScript | Frontend interface |
| Vercel | Frontend deployment |
| Python / Flask | Rendering worker API |
| Video-processing dependencies | Rendering pipeline; see worker requirements |
| Supabase migrations | Planned generation-history / storage schema |

## Architecture

```text
Browser
  │ prompt / request
  ▼
Web frontend (Vercel)
  │ API request
  ▼
Python rendering worker
  │
  ├── Validate job
  ├── Render video
  └── Return job result / status
          │
          ▼
      Generated media
```

The diagram represents the intended frontend-to-worker boundary. End-to-end generation requires the worker to be deployed and configured.

## Run locally

### Frontend

The frontend is located in `web/`. Serve the static files locally or use the project's configured development tooling.

### Worker

The worker source is in `worker/`. Install dependencies from its requirements file, configure the API base URL and run the Flask application according to the worker entry point. Keep service credentials in environment variables, never in committed source.

## Live frontend

- **Website:** https://cineflow-ai-six.vercel.app/
- **Portfolio overview:** https://srujan-portfolio-dun.vercel.app/projects/cineflow-ai/

## Current limitations

The frontend deployment alone does not confirm that video generation works. The worker must be deployed, reachable and configured at the expected API URL. Backend source and processing infrastructure have been identified as separate deployment requirements.

## Roadmap

- Complete and verify the rendering worker.
- Add asynchronous job status and progress updates.
- Store generated media in managed object storage.
- Add job history, retries and cancellation.
- Add quotas, validation, observability and resource limits.
- Test complete generation from browser request through final media delivery.

## Author

**Srujan** · [GitHub](https://github.com/Srujan3208)
