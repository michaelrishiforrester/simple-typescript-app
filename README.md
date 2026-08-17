# simple-typescript-app

A small TypeScript application used to demonstrate a CI/CD pipeline end to end.

## What it shows

The application itself is deliberately minimal. The interesting parts are the
build and deploy definitions:

| File | Role |
|---|---|
| `buildspec.yml`, `buildspecs/` | CodeBuild build definitions |
| `appspec.yml` | CodeDeploy deployment definition |
| `Dockerfile` | Container build |
| `scripts/` | Deployment lifecycle hooks |

## Running it

```bash
npm install
npm run build
```

`SECURITY.md` carries the security policy and `Setup.md` the pipeline setup
walkthrough.
