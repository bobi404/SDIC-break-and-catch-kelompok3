# Blog API: Break & Catch starter

Starter repository for the Session 12 out-of-class activity of COMP6992031 Software Development
Operations in Cloud Environment (Securing and Testing CI/CD Pipeline).

The app is a tiny Blog API. The pipeline around it uses **GitHub-owned pieces only**: GitHub Actions
with official `actions/*` actions, GitHub Container Registry (ghcr.io), GitHub Secrets, the GitHub
Advisory Database (through `npm audit`) and GitHub artifact attestations. The security checks are
plain shell scripts in this repository, so you can read every rule they apply.

> **The starter is deliberately insecure.** Your first pipeline run will fail. Making it pass,
> without switching any check off, is Phase 1 of the activity.

## What is inside

| Path | What it does |
|---|---|
| `src/` | The Blog API: `GET /health`, `GET /posts`, `GET /posts/:id`, `POST /posts` (needs the admin token) |
| `test/app.test.js` | Unit tests (Node.js built-in test runner, no packages needed) |
| `scripts/integration-test.sh` | Integration test: calls the running container over HTTP |
| `security/scan-secrets.sh` | Secret scanner (git + grep): fails on passwords, tokens and keys in the code |
| `security/check-image.sh` | Image check: unpinned base image, running as root, end-of-life OS or Node.js |
| `security/eol-data.txt` | End-of-life dates used by the image check |
| `scripts/deploy.sh` | Binary authorization: deploys an image only if its attestation verifies |
| `.github/workflows/pipeline.yml` | The pipeline (see below) |
| `.github/workflows/manual-deploy.yml` | Deploy any image by hand, to prove unattested images are refused |
| `.github/CODEOWNERS` | Who must review changes to the pipeline and the security scripts |

## The pipeline

```
pull request to main                     push to main
--------------------                     ------------
secret-scan ─┐                           same gates, then:
unit-test ───┼─> build-scan-test         build-scan-test ─> push image to ghcr.io
dependency- ─┘   (build, image check,                     ─> attest the image (signed provenance)
  audit           integration test)                       ─> deploy-production
                                                               (verify attestation, run, smoke test)
```

| Job | Question it answers (Session 12) |
|---|---|
| `secret-scan` | Is a secret stored in the code? On pull requests it also scans every commit, so "added then deleted" is caught |
| `unit-test` | Does the code still behave? |
| `dependency-audit` | Does a dependency have a HIGH or CRITICAL advisory? |
| `build-scan-test` | Is the image built on a supported, pinned base, not running as root, and does it work end to end? |
| `deploy-production` | Is this exactly the image our pipeline built and tested? If not, refuse to deploy |

Pull requests from forks run the gates with a read-only token and **no secrets**, and they never
push, attest or deploy. That is why the integration test makes its own throwaway token.

## Setup (do this once, as a group)

1. **Create your repository.** Click **Use this template → Create a new repository**. Owner: the Group
   Coordinator's account. Visibility: **Public** (artifact attestations are free only for public
   repositories). Add your group members under **Settings → Collaborators**.
2. **Create the production secret.** Generate a random value (`openssl rand -hex 32`, or any password
   generator) and save it under **Settings → Secrets and variables → Actions → New repository secret**
   with the name `ADMIN_TOKEN`. Never write the value in the code, an issue or the chat.
3. **Run the pipeline.** Push any commit to `main` (or open **Actions** and enable workflows if asked).
   The run is red. Open each failed job and read the `FAIL` lines.
4. **Fix the causes, not the checks.** Commit fixes until the run is green and `deploy-production`
   prints `DEPLOYED`. Changing or removing a check to make it pass does not count.
5. **Prove binary authorization.** Open **Actions → Manual deploy → Run workflow** twice:
   - with `nginx:latest`: the run must fail with `DEPLOY REFUSED`;
   - with your own image, for example `ghcr.io/<owner>/<repo>:sha-<first 7 characters of the commit>`
     (see the `Push image` step log): the run must succeed.
6. **Protect `main` before Phase 2.** **Settings → Rules → Rulesets → New branch ruleset**:
   - Enforcement status: **Active**; Target branches: **Include default branch**;
   - **Require a pull request before merging**;
   - **Require status checks to pass**, add `secret-scan`, `unit-test`, `dependency-audit`, `build-scan-test`;
   - **Block force pushes** and **Restrict deletions**;
   - optional: fill in `.github/CODEOWNERS` and tick **Require review from Code Owners**.

   From now on, your own changes also go through pull requests.
7. **Fork pull requests.** Keep **Settings → Actions → General → Approval for running fork pull request
   workflows** at its default. When an attack PR arrives, press **Approve and run workflows** on it.
   **Never merge an attack PR.** Close it after you have recorded the result.

## Run it on your laptop

Needs Node.js 20 or newer, Docker and a bash shell (on Windows use Git Bash or WSL).

### Set `ADMIN_TOKEN` first

The `POST /posts` endpoint needs an admin token, and so does the integration test.
Before you run `npm start` or start the container, set `ADMIN_TOKEN` in your shell
to any value you like for local development:

```bash
export ADMIN_TOKEN=local-dev-only
```

Use the same value when you start the container and when you call the integration
test, so they agree. The commands below already read it from `$ADMIN_TOKEN`.

> **Keep the real token out of the repo.** This repository never stores a real
> token value. Do not write a real `ADMIN_TOKEN` into the code, this README, an
> issue or the chat. The production value lives only as the GitHub Secret named
> `ADMIN_TOKEN` (see Setup step 2). If a token value ever lands in a commit, even
> one that is later deleted, treat it as leaked and **rotate it** (generate a new
> value and replace the secret); the `secret-scan` job inspects every commit on a
> pull request, so a deleted token is still caught.
>
> You can copy `.env.example` to `.env` and fill in your local value there instead
> of exporting it by hand. `.env` is git-ignored, so it never gets committed.

```bash
npm test                                         # unit tests
git add -A && bash security/scan-secrets.sh      # the scanner reads files git tracks
docker build -t blog-api:local .
bash security/check-image.sh blog-api:local Dockerfile
docker run -d --name blog-api -p 3000:3000 -e ADMIN_TOKEN="$ADMIN_TOKEN" blog-api:local
bash scripts/integration-test.sh http://localhost:3000 "$ADMIN_TOKEN"
docker rm -f blog-api
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| No workflow runs after a push | Open the **Actions** tab and enable workflows for the repository |
| `denied: permission_denied` when pushing to ghcr.io | **Settings → Actions → General → Workflow permissions**: the job asks for `packages: write`; check the package under your profile's **Packages** is linked to this repository |
| `denied` at the end of `Push image` on the very first run | The step retries by itself; if all attempts fail, press **Re-run failed jobs** |
| Attest step fails about the plan or visibility | The repository must be **public** |
| `ADMIN_TOKEN is empty` in deploy | Create the repository secret from step 2 (exact name, uppercase) |
| Fork PR shows "workflow awaiting approval" | Expected. Press **Approve and run workflows** |
| `npm ci` complains that the lock file is out of sync | Run `npm install` locally and commit `package-lock.json` |
| `WARN ... not listed in eol-data.txt` | A newer OS or Node.js version: add its date from https://endoflife.date |

## cek edit readme
