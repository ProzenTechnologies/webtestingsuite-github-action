# Web Testing Suite Run (GitHub Action)

Run Web Testing Suite test runs against your website and APIs, and gate the build on the result, directly inside GitHub Actions workflows.

---

## Usage in GitHub Workflows

### Option 1: Official GitHub Action (Standard)
When using the published action repository:
```yaml
name: Web Testing
on: [push, pull_request]

jobs:
  web-testing:
    runs-on: ubuntu-latest
    permissions:
      security-events: write
      contents: read
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Run Web Testing Suite
        uses: ProzenTechnologies/webtestingsuite-github-action@v1
        with:
          url: https://example.com
          api-url: https://webtestingsuite.com
          api-key: ${{ secrets.WTS_API_KEY }}
          fail-under: 80
          fail-on: critical
          sarif-file: wts.sarif
          sarif-target: index.html
          # repo-path: .   # optional: also analyse this checkout (needs actions/checkout first)

      - name: Upload to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: wts.sarif
```

### Only the journeys a change affects
Set `changed-files` to choose journeys for the files a change touched, using the project's change map (Project > Test inputs > Change map). Use `auto` on a pull request (the files changed since the base branch, read with git: check out with `fetch-depth: 0`), or a list of paths, one per line or comma separated, for example from a changed-files step. With no match, or outside a pull request, every journey runs and the run says so. At most 2000 files.

### Analysing the repository too
Set `repo-path` to the checked-out folder to analyse its source in the same run. The files are uploaded to your WTS workspace (dependency, build and tool folders, except the test and JaCoCo reports inside Maven's `target/` and Gradle's `build/`, binaries and very large files are left out and logged; at most 3,000 files and about 7.5 MB, and hitting a limit makes the run partial). The run counts against the monthly run allowance like any other. The test and coverage reports in the checkout are uploaded with it and read by Source Code Testing: JUnit XML, Cucumber JSON (`cucumber*.json`), LCOV, Cobertura, JaCoCo (`jacoco*.xml`), Go (`coverage.out`) and `coverage-summary.json`; inside a `coverage/` folder only these report files are kept. There is no free or offline repository scan, and the API key's plan must include API access.

### Option 2: Extracted Action (no dependency on the public repository)
From the Action zip (`/api/developer/packages/github-action` on your workspace's developer page), extracted into your repository:
```yaml
      # Extracted into .github/actions/wts:
      - uses: ./.github/actions/wts
        with:
          url: https://example.com
          api-url: https://webtestingsuite.com
          api-key: ${{ secrets.WTS_API_KEY }}
          sarif-file: wts.sarif
```

### Option 3: Direct CLI Runner (Zero Action Dependencies)
Run tests with no custom GitHub Action installation required:
```yaml
      - name: Run web tests via CLI
        run: |
          npx @webtestingsuite/cli run https://example.com \
            --api-url https://webtestingsuite.com \
            --api-key "${{ secrets.WTS_API_KEY }}" \
            --fail-under 80 \
            --fail-on critical \
            --format sarif \
            --output wts.sarif
        env:
          WTS_API_KEY: ${{ secrets.WTS_API_KEY }}

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: wts.sarif
```

---

## Inputs

| Input | Description | Required | Default |
| :--- | :--- | :--- | :--- |
| `url` | Website URL to test (a public address starting with `https://`; with `agent: true` also `localhost` or a private address) | **Yes** | — |
| `api-key` | WTS API Key (store securely in GitHub Secrets as `WTS_API_KEY`) | **Yes** | — |
| `api-url` | Base URL of your WTS backend (e.g. `https://webtestingsuite.com`) | **Yes** | — |
| `level` | Test level: `quick`, `full`, or `custom` | No | `quick` |
| `frameworks` | Comma-separated list of framework IDs (release-readiness, performance-reliability) (used when `level: custom`) | No | `""` |
| `project-id` | Optional WTS project ID to file the run under | No | `""` |
| `authenticated` | `true` runs signed in with the login saved for the project (the project needs one) | No | `false` |
| `crawl-depth` | How many links deep to follow from the start page (1-10; your plan may lower it) | No | plan default |
| `crawl-limit` | Most pages to test (1-500; your plan may lower it) | No | plan default |
| `repo-path` | Directory of the checked-out repository to analyse together with the site (run `actions/checkout` first). Source files are uploaded and the run counts against the same monthly run allowance as any other. Needs a plan with API access. | No | `""` |
| `changed-files` | Choose the journeys for the files a change touched: `auto` on a pull request, or a list of paths (one per line or comma separated, at most 2000). Without a match every journey runs. |
| `setup-suite` | Name of a REST suite of the project to run before the run (creates test data). The values it extracts are `{{var.NAME}}` in every test. The self-hosted agent does not run it | No | `""` |
| `teardown-suite` | Name of a REST suite of the project to run after the run (removes test data), even when the run failed. The self-hosted agent does not run it | No | `""` |
| `browser-load-minutes` | Browser-load minutes you accept for a run whose load test uses real browsers (Browser load add-on): a whole number, at least the estimate the step prints when it refuses the run. Not together with `skip-browser-load` | No | `""` |
| `skip-browser-load` | `true` runs without the real browsers in the load test, so no browser-load minutes are used | No | `false` |
| `fail-under` | Fail the job if the score is lower than this threshold (`0`–`100`) | No | `""` |
| `fail-on` | Fail the job if issues at or above this severity exist: `critical`, `high`, `medium`, `low`, `none` | No | `none` |
| `min-coverage` | Fail the job if less than this share (`0`–`100`) of the pages found was tested. `100` also fails a run that left any area unchecked | No | `""` |
| `run-rest` | When a plan's page limit left pages untested, run up to this many more runs of them (`0`–`10`). Pro and above; each counts against your quota. `scan-rest` is the same input under its old name | No | `0` |
| `on-pages-left` | What to do when pages are still left after the run and any follow-ups: `ignore`, `warn` or `fail` | No | `warn` |
| `sarif-file` | File path to write SARIF 2.1.0 output (for `upload-sarif@v3`) | No | `""` |
| `sarif-target` | Target repository file to anchor web findings to in Code Scanning | No | `index.html` |
| `junit-file` | File path to write JUnit XML results for CI test reporters | No | `""` |
| `llm-json-detail` | `full` (default) or `compact`. `compact` keeps two examples and shorter code per finding and leaves out module details, for a smaller file | No | `full` |
| `llm-json-file` | File path to write a compact, LLM-ready JSON report for your own AI coding agent | No | `""` |
| `html-file` | File path to write a self-contained HTML report | No | `""` |
| `timeout` | Timeout in seconds to wait for the run to finish | No | `900` |
| `agent` | `true` tests from this job with the self-hosted agent, so `url` may be `localhost` or a private address (Pro and above). The Action creates the run with every input above (level, `frameworks`, `project-id`, `repo-path`, `changed-files`, browser-load inputs) and the agent carries it. An input the agent cannot honour fails the step by name: `run-rest` cannot be used with `agent: true` | No | `false` |
| `agent-credential` | The agent credential (`wtsa_...`) from Settings → Agents. Store it as a secret. Required when `agent` is `true` | No | `""` |
| `agent-pool` | Agent pool id to run on. Default: the default pool of the project | No | `""` |
| `agent-targets` | What the agent may let Web Testing Suite reach (hosts, `host:port`, IPv4 ranges). Default: the host of `url` | No | `""` |
| `agent-version` | Major version of `@webtestingsuite/agent` to run | No | `2` |

---

## Outputs

| Output | Description |
| :--- | :--- |
| `run-id` | Unique ID of the finished run (`scan-id` holds the same value, kept for existing workflows) |
| `score` | Overall test score (`0`–`100`) |
| `coverage` | `complete`, `sampled` or `partial`: how much of the site the run covered (of the last run when `run-rest` ran) |
| `pages-remaining` | Pages found but not tested |
| `pages-left` | Pages still left after the run and any follow-ups |
| `units` | Runs used against your plan, follow-ups included |
| `session-id` | The run session, to continue it later |
| `passed` | Boolean (`true` or `false`) indicating if quality gates passed |
| `report-url` | Web link to the interactive HTML report in the WTS dashboard |

---

## Package Distribution

Authenticated developers can download the standalone pre-packaged GitHub Action directly:
- `GET https://webtestingsuite.com/api/developer/packages/github-action`

## License

Commercial software. Copyright (c) 2026 Prozen Technologies OPC Pvt Ltd. All rights reserved. Web Testing Suite is a product of Prozen Technologies OPC Pvt Ltd. Use is governed by the LICENSE file included with this package and the [Terms of Service](https://webtestingsuite.com/terms-of-service).
