# 12. CI/CD pipeline

**In short:** run every check in parallel, deploy staging automatically, and let a person
release production.

```
install  →  verify (lint, typecheck, knip, build, test)  →  secret-detection  →  deploy
```

## Checks

- **Run on** PRs, the default branch and release branches only.
- **Install** with a frozen lockfile (`npm ci`). Registry tokens are masked CI secrets.
- **Verify is five parallel jobs**, so one run shows every failure.
- **New check = new job.** Don't append it to an existing one.
- **Build only proves it compiles.** No deploy secrets, no source-map upload.
- **Lint the whole repo**, not just `src/`.
- **Set the Node version and cache once**, matching `.nvmrc` and `engines`.

## Local gates

- **Pre-commit:** lint-staged, type check, Knip.
- **Pre-push:** tests.
- **Check the hooks are installed.** Husky needs a `prepare` script.

## Deploy

- **Staging is automatic** on a push to `staging`.
- **Production waits for a person.** Merged means "ready to release", not "released".
- **No skipping checks.** Deploy needs every earlier job to pass.
- **Deploy the verified commit**, built with the target environment's values. A staging
  bundle can't be reused for production (§7).
- **Keep production secrets on the production environment.** On the repo, every PR pipeline
  can read them.
- **Upload source maps here**, tagged with the commit SHA, then remove them from the
  output.
- **One deploy at a time** per environment. Never cancel a running one.
- **Smoke-check the live URL** afterwards.
- **Roll back** by redeploying the last good commit through the same job, not from a laptop.

### Make "manual" real

- **GitHub Actions:** the `production` environment needs **required reviewers** in the
  repo settings. Without them it deploys immediately.
  - On Free, Pro and Team plans this works only for public repos. For private ones, use a
    separate `workflow_dispatch` workflow that checks CI passed.
- **GitLab CI:** put `when: manual` inside `rules`, leave `allow_failure` unset, and use a
  protected environment or branch.

## GitHub Actions sketch

```yaml
jobs:
  install: { … }
  lint:      { needs: install, steps: [ …, run: npm run lint ] }
  typecheck: { needs: install, steps: [ …, run: npm run typecheck ] }
  knip:      { needs: install, steps: [ …, run: npx knip, run: npx knip --production ] }
  build:     { needs: install, steps: [ …, run: npx vite build ] }
  test:      { needs: install, steps: [ …, run: npm test -- --coverage ] }
  secret-detection: { needs: install, steps: [ … ] }

  deploy-staging:              # automatic
    needs: [lint, typecheck, knip, build, test, secret-detection]
    if: github.ref == 'refs/heads/staging'
    environment: staging
    concurrency: { group: deploy-staging, cancel-in-progress: false }
    steps: [ …, run: npm run deploy ]

  deploy-production:           # waits for a required reviewer
    needs: [lint, typecheck, knip, build, test, secret-detection]
    if: github.ref == 'refs/heads/main'
    environment: production
    concurrency: { group: deploy-production, cancel-in-progress: false }
    steps: [ …, run: npm run deploy ]
```

## GitLab CI sketch

```yaml
.deploy:                       # no `needs`, so it waits for every earlier stage
  stage: deploy
  script: [ npm ci, npm run deploy ]

deploy-staging:                # automatic
  extends: .deploy
  environment: { name: staging }
  resource_group: staging
  rules:
    - if: $CI_COMMIT_BRANCH == "staging"

deploy-production:             # someone presses play
  extends: .deploy
  environment: { name: production }
  resource_group: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```
