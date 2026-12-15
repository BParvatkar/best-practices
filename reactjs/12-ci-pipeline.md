# 12. CI/CD pipeline

Use one pipeline shape across all your frontend repos, so a reviewer moving between them
reads the same structure everywhere. The rules are CI-provider-agnostic; the sketches
use GitHub Actions and GitLab CI terms.

- **Pipelines run for pull/merge requests, the default branch, and long-lived release
  branches** (for example `staging`), and nothing else. Without that filter, a
  topic-branch push and its PR each start a pipeline for the same commit.
- **Stages are `install` → `verify` → `secret-detection` → `deploy`.**
  - `install` authenticates to private registries from a **masked CI secret**, never a
    committed token, and installs with a frozen lockfile (`npm ci`,
    `yarn install --frozen-lockfile` / `--immutable`, `pnpm install --frozen-lockfile`).
    An out-of-date lockfile then fails the pipeline instead of being silently resolved.
    Cache or pass `node_modules` on to the verify jobs.
  - `secret-detection` runs a secret scanner (for example GitLab's Secret Detection
    template, gitleaks, or the provider's push protection).
  - `deploy` ships a verified commit: automatically to staging, manually to production
    (see "Deploy" below). It never runs for pull/merge requests.
- **`verify` is five parallel jobs: `lint`, `typecheck`, `knip`, `build`, `test`**, each
  depending only on `install`. They are split rather than chained so one pipeline reports
  every failure at once; a single job would stop at the first. This is the same reason
  the test script has no `--bail` (§11.6).
- **`build` proves the bundle compiles; it doesn't deploy.** If the package's `build`
  script also uploads source maps to a monitoring service (Sentry, …), CI calls the
  bundler directly (`vite build`, not `npm run build`). Source-map upload needs deploy
  secrets and belongs to the deploy jobs. A verify build that needs deploy secrets is a
  coupling to undo.
  - If the build depends on the target environment, set it per branch (default branch
    → `production`, everything else → `staging`) in the build and deploy jobs alone. Note
    that PR/MR pipelines usually don't expose a branch variable the same way branch
    pipelines do, so check which value PR builds actually get.
- **Node version and cache are set once** (a shared default or a reusable setup step),
  matching `engines` in `package.json` and `.nvmrc`, with the package-manager cache
  keyed on the lockfile. Jobs declare only what differs.
- **Lint covers the whole repo, not just `src/`.** Otherwise root config files
  (`eslint.config.mjs`, `jest.config.js`, `vite.config.ts`, …) are linted by no gate.
- **Local gates exist and fail closed.** Pre-commit runs `lint-staged`, the type check
  and `knip`; pre-push runs the tests (§11.7, §13). Check that they are actually
  installed: husky without a `prepare` script installs no hooks, and a `.lintstagedrc`
  with `lint-staged` not installed is dead config. Either way, CI becomes the _first_
  gate instead of the last, and formatting drift lands in every diff as noise.

**Adding a check means adding a job**, not appending a command to an existing one, which
would hide its failure behind an unrelated one.

## Deploy

- **Staging deploys automatically; production deploys only when a person starts it.** A
  push to `staging` deploys to staging once every check passes. A push to the default
  branch runs the same checks, then stops and waits for someone to release it. Merging
  means "ready to release", not "released".
- **Deploy needs every earlier job to pass**: all five verify jobs and
  `secret-detection`. The manual step decides _when_ to release; it is not a way around
  a red check.
- **Make the manual step real in your CI provider.**
  - GitHub Actions: the job targets an `environment` named `production` that has
    **required reviewers** set in the repository settings. The YAML alone isn't enough:
    without that setting the job deploys straight away. On the Free, Pro and Team plans,
    required reviewers work only for public repos. For a private repo on those plans,
    move the production deploy to a separate `workflow_dispatch` workflow, and have it
    check that the commit's CI passed.
  - GitLab CI: `when: manual` inside `rules`. Leave `allow_failure` at its default there
    (`false`): the pipeline shows as "blocked" until someone starts the job, and a failed
    production deploy turns it red. Limit who can start the job with a protected
    environment (Premium and Ultimate) or a protected branch.
- **Deploy the commit that was verified.** The deploy job checks out the pipeline's own
  commit, installs from the same lockfile, and builds with the target environment's
  values. Bundlers inline env vars at build time (§7), so a staging bundle can't be
  promoted to production as is.
- **Deploy secrets belong to the environment, not the repo.** Production credentials are
  readable only by the production deploy job, never by verify jobs or PR pipelines.
- **Source maps are uploaded here**, tagged with the commit SHA as the release, and
  removed from the output before it is published.
- **One deploy per environment at a time** (`concurrency` in GitHub Actions,
  `resource_group` in GitLab CI), and never cancel one that is already running.
- **Check the result, and know the way back.** The job ends with a smoke check that the
  live URL serves the new release. A rollback redeploys the last good commit through the
  same job, not by hand from someone's laptop.

## Pipeline sketch

```yaml
# GitHub Actions sketch: one job per check, all needing install
jobs:
  install: { … }               # checkout, setup-node with cache, npm ci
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

  deploy-production:           # manual: waits for a required reviewer
    needs: [lint, typecheck, knip, build, test, secret-detection]
    if: github.ref == 'refs/heads/main'
    environment: production
    concurrency: { group: deploy-production, cancel-in-progress: false }
    steps: [ …, run: npm run deploy ]
```

In GitLab CI, the same shape is a hidden `.verify` template that each check `extends`,
with `needs: [install]`, and a `.deploy` template for the two deploy jobs. `.deploy` has
no `needs`, so it waits for every earlier stage:

```yaml
.deploy:
  stage: deploy
  script: [ npm ci, npm run deploy ]

deploy-staging:                # automatic
  extends: .deploy
  environment: { name: staging }
  resource_group: staging
  rules:
    - if: $CI_COMMIT_BRANCH == "staging"

deploy-production:             # manual: someone presses play
  extends: .deploy
  environment: { name: production }
  resource_group: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

## ❌ Anti-patterns

- **A test job that can't fail honestly**: `jest --bail --passWithNoTests`. An empty
  suite passes, and the first failure hides the rest, which defeats the point of running
  verify jobs in parallel.
- **Deploy concerns coupled into the CI build**: a bundler plugin that uploads source
  maps during every `build` and throws when the release SHA or auth token is missing.
- **Production deployed on merge**, or a "manual" production job with nothing behind it:
  a GitHub `environment: production` with no required reviewers deploys immediately.
- **A deploy that can skip the checks**: a deploy job with no dependency on the verify
  jobs, or a release run from a laptop.
- **Production secrets set at repo level**, where every PR pipeline can read them.
- **Missing pipeline pieces**: no rule for the release branch, no secret detection, no
  dead-code check.
- **A lint script that only covers `src`** (`eslint src`), so root configs and test
  setup files are never linted.
- **No local enforcement**: husky listed as a dependency but never installed, hooks that
  gate nothing, lint-staged config with no lint-staged. The measurable result is a large
  share of files failing `prettier --check` and an import order that violates the repo's
  own config.
