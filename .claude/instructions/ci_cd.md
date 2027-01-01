# CI/CD

## CI

`.github/workflows/ci.yml` runs on pull requests only. A new push cancels the older run for the same PR, and merging to `main` does not repeat it.

The single `test` job installs with `npm ci` on the Node version in `.nvmrc`, then runs the dependency audit, formatting check, lint, typecheck, tests and build.

## CD

No deploy job. This is a template — downstream product repos wire up their own CD.

## When forking this template into a product frontend

SPAs built from this template typically deploy to a static host. Two common patterns:

**Cloudflare Pages (recommended for SPAs):** Do NOT add a workflow to the repo. Wire it up in the Cloudflare Pages dashboard — connect the GitHub repo, set the production branch to `main`, let Pages auto-detect Vite and run `npm run build`. Document the branch-to-environment mapping and env-var names (`VITE_*`) in the repo's own `AGENTS.md` or a dedicated file linked from it so future contributors don't look for a workflow that isn't there.

**Any other static host (Vercel, Netlify, S3/CloudFront):** Append a `deploy` job to `ci.yml` gated on `needs: [test]`, and add a `push` trigger for `main`, because CI runs on pull requests only. With that trigger, set the `concurrency` group to `ci-${{ github.event.pull_request.number || github.sha }}` so each merge keeps its own group. In the job, run `npm run build`, then `rsync`/`aws s3 sync`/`vercel deploy` the `dist/` output. Example shape:

```yaml
deploy:
  needs: [test]
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v7
    - uses: actions/setup-node@v7
      with:
        node-version-file: ".nvmrc"
        cache: "npm"
    - run: npm ci
    - run: npm run build
    - name: Deploy
      run: # provider-specific command here
      env:
        # provider-specific secrets
```

Always have tests gate the deploy. `npm run build` in `test` already gives you a build guarantee, but re-running it in the deploy step keeps the deploy artifact pristine and scoped to that job.
