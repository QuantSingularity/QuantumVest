# CI/CD Pipeline

QuantumVest uses a single GitHub Actions workflow, [`cicd.yml`](../workflows/cicd.yml), to validate every change. It contains nine jobs: one formatting gate followed by eight jobs that run in parallel and cover the backend, AI models, web app, mobile app, smart contracts, documentation, infrastructure, and shell scripts. See the [root README](../../README.md) for the project overview.

## Triggers

| Trigger             | Scope                          | Purpose                                         |
| :------------------ | :----------------------------- | :---------------------------------------------- |
| `push`              | `main` and `develop`           | Validate every commit that lands on a main line |
| `pull_request`      | Targeting `main` and `develop` | Block merges that fail any check                |
| `workflow_dispatch` | Any branch, run manually       | On-demand execution                             |

## Pipeline Overview

```mermaid
flowchart LR
    cq["1. Code Quality Checks"] --> be["2. Backend Test & Build"]
    cq --> ai["3. AI Models Test & Validation"]
    cq --> web["4. Web-Frontend Test & Build"]
    cq --> mob["5. Mobile-Frontend Test & Build"]
    cq --> sc["6. Blockchain Contracts"]
    cq --> docs["7. Docs Validation"]
    cq --> infra["8. Infrastructure Validation"]
    cq --> scripts["9. Scripts Validation"]
```

| #   | Job ID                        | Display name                 | Depends on     | Timeout    | Runtime                              |
| :-- | :---------------------------- | :--------------------------- | :------------- | :--------- | :----------------------------------- |
| 1   | `code_quality`                | Code Quality Checks          | None           | Default    | Python 3.11, Node 20                 |
| 2   | `backend_test_build`          | Backend Test & Build         | `code_quality` | Default    | Python 3.11, Docker                  |
| 3   | `ai_models_test`              | AI Models Test & Validation  | `code_quality` | 45 minutes | Python 3.11                          |
| 4   | `web-frontend_test_and_build` | Web-Frontend Test & Build    | `code_quality` | Default    | Node 20                              |
| 5   | `mobile_frontend`             | Mobile-Frontend Test & Build | `code_quality` | Default    | Node 20                              |
| 6   | `blockchain_tests`            | Blockchain Contracts         | `code_quality` | Default    | Node 20                              |
| 7   | `docs_validation`             | Docs Validation              | `code_quality` | 10 minutes | Node 20, Python 3.11                 |
| 8   | `infrastructure_validation`   | Infrastructure Validation    | `code_quality` | 30 minutes | Python 3.11, Terraform, Helm, Docker |
| 9   | `scripts_validation`          | Scripts Validation           | `code_quality` | 10 minutes | Python 3.11                          |

If Code Quality Checks fails, none of the other eight jobs start, so formatting problems fail the run before any heavy dependencies are installed.

## Job 1: Code Quality Checks

| Stage                 | Control area          | Detail                                                                                               |
| :-------------------- | :-------------------- | :--------------------------------------------------------------------------------------------------- |
| Source integrity      | Checkout              | Full repository checkout with complete Git history (`fetch-depth: 0`)                                |
| Python runtime        | Standardization       | Python 3.11 with `autoflake` and `black==25.11.0` (pinned so a new release cannot change formatting) |
| Python hygiene        | Unused code           | `autoflake --remove-all-unused-imports --remove-unused-variables --recursive --check .`              |
| Python style          | Formatting            | `black . --check` across the whole repository                                                        |
| Node runtime          | Standardization       | Node.js 20 with `prettier` and `prettier-plugin-solidity` installed globally                         |
| Repository formatting | Prettier              | Checks `js`, `jsx`, `ts`, `tsx`, `json`, `html`, `css`, `md`, `sol`, `yml`, and `yaml` files         |
| Compliance gate       | Fail on any deviation | Both checks are non-mutating, so a formatting difference fails the job instead of rewriting code     |

The repository's `.prettierignore` excludes `infrastructure/kubernetes/templates/`, because Helm templates contain Go template actions that are not valid YAML. The Infrastructure Validation job renders and validates them instead.

## Job 2: Backend Test & Build

| Stage                | Control area   | Detail                                                                                                                                                     |
| :------------------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Environment          | Dependencies   | Python 3.11 with pip caching keyed on `code/backend/requirements.txt`; installs `pytest`, `pytest-cov`, and `pytest-asyncio` separately                    |
| Tests                | Backend suite  | `pytest tests/ --tb=short --strict-markers -v --cov=. --cov-report=xml:coverage.xml` from `code/backend`                                                   |
| Reporting            | Coverage       | Uploads `backend-coverage-report` (`coverage.xml`) on every run, even when tests fail, kept for 30 days                                                    |
| Image build          | Backend image  | Builds `code/Dockerfile` with `code` as the context (so `ai_models` is bundled), tagged `quantumvest-backend:ci`, with a GitHub Actions layer cache        |
| Container security   | Non-root check | Fails if the image runs as user id 0                                                                                                                       |
| Runtime verification | Smoke test     | Starts the image on port 5000 with `FLASK_ENV=docker`, CI-only secrets, a temporary SQLite database, `AI_AUTO_TRAIN=false`, and `BLOCKCHAIN_ENABLED=false` |
| Runtime verification | Health check   | Polls `/api/v1/health` (up to 30 attempts, 2 seconds apart) and requires the response to report `"status":"healthy"`                                       |
| Runtime verification | Metrics        | Requires `/metrics` to expose `http_requests_total`                                                                                                        |
| Cleanup              | Container      | Prints container logs when a step fails and always removes the smoke test container                                                                        |

## Job 3: AI Models Test & Validation

| Stage             | Control area        | Detail                                                                                                                                                                                                         |
| :---------------- | :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Environment       | Import path         | `PYTHONPATH` points at `code/`, because `ai_models` is imported as a top-level package. `TF_CPP_MIN_LOG_LEVEL=2` quiets TensorFlow and `CUDA_VISIBLE_DEVICES` is empty so no GPU is used                       |
| Dependencies      | Development extras  | Installs `code/ai_models/requirements-dev.txt`, which adds CatBoost, `pytest`, and `pytest-cov` to the runtime requirements (including TensorFlow), with pip caching                                           |
| Static validation | Byte-compile        | `python -m compileall -q code/ai_models` over data, models, portfolio, risk, serving, training, evaluation, and tests                                                                                          |
| Static validation | Import verification | Resolves every name in `ai_models.__all__` and imports the `data`, `evaluation`, `exceptions`, `models`, `portfolio`, `risk`, `serving`, `training`, and `advanced_ai_models` modules, then prints the version |
| Tests             | AI model suite      | `pytest tests/` from `code/ai_models` with `--cov=ai_models`, a terminal report that skips fully covered files, and an XML report                                                                              |
| Reporting         | Coverage            | Uploads `ai-models-coverage-report` on every run (a missing file is tolerated), kept for 30 days                                                                                                               |

## Job 4: Web-Frontend Test & Build

| Stage        | Control area   | Detail                                                                                                              |
| :----------- | :------------- | :------------------------------------------------------------------------------------------------------------------ |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `web-frontend/package-lock.json`, running in the `web-frontend` directory      |
| Dependencies | Locked install | `npm ci --legacy-peer-deps`, which installs exactly what the lock file pins and tolerates peer dependency conflicts |
| Tests        | Jest           | `CI=true npm test`, which runs Jest with coverage                                                                   |
| Build        | Production     | `CI=false npm run build` (Vite, which writes to `build/`)                                                           |
| Reporting    | Artifact       | Uploads `frontend-dist` (`web-frontend/build/`) on success, kept for 7 days                                         |

## Job 5: Mobile-Frontend Test & Build

| Stage        | Control area   | Detail                                                                          |
| :----------- | :------------- | :------------------------------------------------------------------------------ |
| Environment  | Node runtime   | Node.js 20 with npm caching keyed on `mobile-frontend/package-lock.json`        |
| Dependencies | Locked install | `npm ci --legacy-peer-deps` in `mobile-frontend`                                |
| Tests        | Jest           | `npm run test:ci` (coverage, no watch mode, forced exit)                        |
| Build        | Expo web       | `CI=false npm run build:web`, which runs `expo export --platform web`           |
| Reporting    | Artifact       | Uploads `mobile-web-dist` (`mobile-frontend/dist/`) on success, kept for 7 days |

## Job 6: Blockchain Contracts

| Stage        | Control area    | Detail                                                                                                             |
| :----------- | :-------------- | :----------------------------------------------------------------------------------------------------------------- |
| Environment  | Node runtime    | Node.js 20 with npm caching keyed on `code/blockchain/package-lock.json`, running in `code/blockchain`             |
| Dependencies | Install         | `npm install`                                                                                                      |
| Compile      | Truffle         | `npx truffle compile`, using the Solidity compiler from the `solc` npm package                                     |
| Local chain  | Ganache         | Starts Ganache on port 8545 with chain id and network id 1337 and deterministic accounts, logging to `ganache.log` |
| Local chain  | Readiness gate  | Polls `eth_blockNumber` (up to 30 attempts, 2 seconds apart) and prints the Ganache log if it never answers        |
| Tests        | Contract suite  | `npx truffle test --network development`                                                                           |
| Deployment   | Migration check | `npx truffle migrate --network development --reset`, which verifies the full deploy path                           |
| Reporting    | Artifact        | Uploads `blockchain-contracts-build` (`code/blockchain/build/contracts/`) on success, kept for 7 days              |

## Job 7: Docs Validation

| Stage             | Control area             | Detail                                                                                                                                                                                             |
| :---------------- | :----------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Markdown linting  | markdownlint-cli2 0.24.0 | Lints `docs/**/*.md` and the root `README.md`. Line length (MD013) is left to Prettier and a short list of inline HTML elements is allowed for badges and images. Every other default rule applies |
| Link integrity    | lychee 0.24.2 (offline)  | Checks internal links and heading anchors in `docs/**/*.md`, `README.md`, `scripts/README.md`, `infrastructure/README.md`, and `.github/readme/README.md`                                          |
| Code samples      | Syntax validation        | Parses fenced `python` blocks with `ast`, checks `bash`, `sh`, and `shell` blocks with `bash -n`, and parses `json` blocks in `docs/` and the root `README.md`                                     |
| Script docs       | Consistency              | Every `scripts/*.sh` must have a `###` or `####` heading named after it in `docs/CLI.md`, and every script documented that way must exist                                                          |
| Docs index        | Consistency              | Every page in `docs/` and `docs/examples/` must be linked from `docs/README.md`                                                                                                                    |
| Repository weight | Size warning             | Warns (does not fail) about files in `docs/` larger than 5 MB, which currently includes the BMP hero image                                                                                         |
| External links    | Advisory                 | Checks external links with 2 retries and a 20 second timeout, accepting `2xx` and `429`; marked `continue-on-error`, so it never fails the job                                                     |

## Job 8: Infrastructure Validation

Tool versions are pinned in the job: Terraform 1.6.6, TFLint v0.65.0, Kubernetes schemas 1.28.0, kubeconform 0.8.0, Helm v3.16.4, and hadolint 2.15.1. Python tooling comes from `infrastructure/requirements-ci.txt`, and `ANSIBLE_CONFIG` points at `infrastructure/ansible/ansible.cfg`.

| Stage      | Control area        | Detail                                                                                                                                                                                                                           |
| :--------- | :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Terraform  | Formatting          | `terraform fmt -check -recursive -diff` in `infrastructure/terraform`                                                                                                                                                            |
| Terraform  | Validation          | `terraform init -backend=false -input=false`, then `terraform validate`                                                                                                                                                          |
| Terraform  | Variable wiring     | Every root variable must be used in `main.tf` or `outputs.tf`, and every key in an `environments/*/terraform.tfvars` file must be a declared variable                                                                            |
| Terraform  | Linting             | `tflint --recursive --minimum-failure-severity=error` fails on errors and prints warnings                                                                                                                                        |
| Kubernetes | Helm lint           | `helm lint` on the chart with default values and with each of the `dev`, `staging`, and `prod` values files, because the templates are Go templates and cannot be checked as plain YAML                                          |
| Kubernetes | Render and validate | `helm template` for each environment, then `kubeconform -strict` against the 1.28.0 schemas plus the CRDs catalog (kinds with no published schema are skipped)                                                                   |
| Kubernetes | Namespace checks    | Each environment must render exactly one Namespace (`quantumvest-dev`, `quantumvest-staging`, or `quantumvest-production`), and every namespaced resource must sit in it                                                         |
| Kubernetes | Semantic checks     | No resource may be rendered twice (for example an example Secret left in `templates/`), and the backend ConfigMap hosts (`API_URL`, `REDIS_HOST`, `DATABASE_HOST`) must match a rendered Service                                 |
| Kubernetes | Production images   | In `prod`, no Deployment or StatefulSet image may use `latest` or omit a tag                                                                                                                                                     |
| Ansible    | Syntax              | Installs collections from `requirements.yml`, then `ansible-playbook --syntax-check playbooks/main.yml` (using the example inventory when `hosts.yml` is not tracked)                                                            |
| Ansible    | Host matching       | `ansible-playbook --list-hosts` must show at least one host for every play                                                                                                                                                       |
| Ansible    | Linting             | `ansible-lint --offline --profile min`, which requires content to load but does not enforce full style rules                                                                                                                     |
| Ansible    | References          | Every `template` source and every `include_tasks` or `import_tasks` file named in a role must exist                                                                                                                              |
| Ansible    | Template rendering  | Renders the templates of every role that ships any with Ansible's own engine, which catches undefined variables, and fails if any unrendered `{{` expression is left in the output                                               |
| YAML       | yamllint            | Lints the chart's `Chart.yaml`, `values.yaml`, and `environments`, plus `ansible` and `docker-compose.yml`, with the `relaxed` ruleset, line length and truthy checks disabled                                                   |
| Docker     | Compose validation  | Copies `.env.example` to `.env`, then runs `docker compose config --quiet` for the default services and with the `monitoring` profile enabled                                                                                    |
| Docker     | Dockerfile linting  | `hadolint --failure-threshold error` on `infrastructure/docker/Dockerfile.backend` and `infrastructure/docker/Dockerfile.frontend`                                                                                               |
| Docker     | Image builds        | Builds both infrastructure images from the repository root (not pushed), tagged `quantumvest/backend:infra-ci-<sha>` and `quantumvest/frontend:ci-<sha>`, each with its own layer cache; the application image is built in job 2 |
| Secrets    | Hard-coded secrets  | Scans `terraform`, `kubernetes`, and `ansible` for password, secret, API key, and private key patterns, ignoring `.example` files, Markdown, placeholders, and comment lines                                                     |

## Job 9: Scripts Validation

| Stage        | Control area      | Detail                                                                                                                                       |
| :----------- | :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| Static check | ShellCheck        | `shellcheck --severity=warning` on every tracked `*.sh` file; warnings and errors fail the job (`shellcheck-py==0.11.0.1`)                   |
| Static check | Stricter findings | Advisory: `shellcheck --severity=info`, marked `continue-on-error`                                                                           |
| Syntax       | `bash -n`         | Parses every tracked shell script and requires a `bash` or `sh` shebang on the first line                                                    |
| Repository   | Executable bit    | Every tracked `*.sh` file must be mode `100755` in Git; the error message shows the `git update-index --chmod=+x` fix                        |
| Runtime      | `--help` smoke    | Runs `--help` with a 30 second timeout on `cicd`, `deploy`, `dev_workflow`, and `maintenance`, and requires exit code 0 with a usage message |
| Safety       | Clean tree        | Fails if any `--help` run modifies the working tree                                                                                          |
| Scope note   | Excluded scripts  | `run_quantumvest` and `run_all_tests` are not smoke tested, because they start services or run test suites instead of printing usage         |

## Artifacts

| Artifact                     | Produced by                  | Contents                           | Retention |
| :--------------------------- | :--------------------------- | :--------------------------------- | :-------- |
| `backend-coverage-report`    | Backend Test & Build         | `code/backend/coverage.xml`        | 30 days   |
| `ai-models-coverage-report`  | AI Models Test & Validation  | `code/ai_models/coverage.xml`      | 30 days   |
| `frontend-dist`              | Web-Frontend Test & Build    | `web-frontend/build/`              | 7 days    |
| `mobile-web-dist`            | Mobile-Frontend Test & Build | `mobile-frontend/dist/`            | 7 days    |
| `blockchain-contracts-build` | Blockchain Contracts         | `code/blockchain/build/contracts/` | 7 days    |

## Advisory Steps

These steps report problems without failing the pipeline (`continue-on-error: true`):

| Job                | Step                               |
| :----------------- | :--------------------------------- |
| Docs Validation    | External link check                |
| Scripts Validation | ShellCheck stricter style findings |

## Reproducing the Checks Locally

```bash
# Job 1: formatting (from the repository root)
pip install autoflake black==25.11.0
autoflake --remove-all-unused-imports --remove-unused-variables --recursive --check .
black . --check
npm install -g prettier prettier-plugin-solidity
prettier --plugin="$(npm root -g)/prettier-plugin-solidity/dist/index.js" \
  --check "**/*.{js,jsx,ts,tsx,json,html,css,md,sol,yml,yaml}"

# Job 2: backend tests (from code/backend)
pytest tests/ --tb=short --strict-markers --cov=.

# Job 3: AI model tests (from code/ai_models, with requirements-dev.txt installed)
PYTHONPATH=.. pytest tests/ --cov=ai_models

# Job 4: web frontend (from web-frontend)
npm ci --legacy-peer-deps && CI=true npm test && npm run build

# Job 5: mobile frontend (from mobile-frontend)
npm ci --legacy-peer-deps && npm run test:ci && npm run build:web

# Job 6: smart contracts (from code/blockchain, with Ganache running on port 8545)
npm install && npx truffle compile && npx truffle test --network development

# Job 8: Helm and Compose checks (from infrastructure)
(cd kubernetes && helm lint . && for env in dev staging prod; do helm lint . -f "environments/$env/values.yaml"; done)
cp .env.example .env
docker compose config --quiet

# Job 9: shell scripts (from the repository root)
git ls-files -z '*.sh' | xargs -0 shellcheck --severity=warning
```
