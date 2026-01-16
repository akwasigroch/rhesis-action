# Rhesis LLM Testing Action

A GitHub Action to run Rhesis test sets against your LLM endpoints in CI/CD pipelines.

## Usage

```yaml
name: LLM Tests

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Rhesis Tests
        uses: rhesis-ai/rhesis-action@v1
        with:
          api-key: ${{ secrets.RHESIS_API_KEY }}
          endpoint-name: ${{ secrets.RHESIS_ENDPOINT_NAME }}
          test-set-name: ${{ secrets.RHESIS_TEST_SET_NAME }}
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `api-key` | Rhesis API key | Yes | - |
| `endpoint-name` | Name of the endpoint to test | Yes | - |
| `test-set-name` | Name of the test set to run | Yes | - |
| `base-url` | Rhesis API base URL (for self-hosted) | No | `''` |
| `python-version` | Python version to use | No | `'3.11'` |
| `poll-timeout` | Timeout in seconds for test run to appear | No | `'600'` |
| `completion-timeout` | Timeout in seconds for test completion | No | `'1800'` |

## Outputs

| Output | Description |
|--------|-------------|
| `total` | Total number of tests |
| `passed` | Number of passed tests |
| `failed` | Number of failed tests |
| `success-rate` | Test success rate percentage |

## Example with Outputs

```yaml
- name: Run Rhesis Tests
  id: rhesis
  uses: rhesis-ai/rhesis-action@v1
  with:
    api-key: ${{ secrets.RHESIS_API_KEY }}
    endpoint-name: my-chatbot
    test-set-name: regression-tests

- name: Report Results
  if: always()
  run: |
    echo "Total: ${{ steps.rhesis.outputs.total }}"
    echo "Passed: ${{ steps.rhesis.outputs.passed }}"
    echo "Failed: ${{ steps.rhesis.outputs.failed }}"
    echo "Success Rate: ${{ steps.rhesis.outputs.success-rate }}%"
```

## Example with Custom Timeouts

```yaml
- name: Run Rhesis Tests
  uses: rhesis-ai/rhesis-action@v1
  with:
    api-key: ${{ secrets.RHESIS_API_KEY }}
    endpoint-name: my-chatbot
    test-set-name: large-test-suite
    poll-timeout: '900'        # 15 minutes
    completion-timeout: '3600'  # 60 minutes
```

## Setup

### 1. Get Your API Key

1. Log in to [app.rhesis.ai](https://app.rhesis.ai)
2. Navigate to **API Tokens**
3. Generate a new API Token

### 2. Configure GitHub Secrets

Go to your repository **Settings** → **Secrets and variables** → **Actions** and add:

| Secret | Description |
|--------|-------------|
| `RHESIS_API_KEY` | Your Rhesis API key |
| `RHESIS_ENDPOINT_NAME` | The endpoint name to test |
| `RHESIS_TEST_SET_NAME` | The test set name to run |

### 3. Create Your Workflow

Copy the usage example above into `.github/workflows/rhesis-tests.yml` in your repository.

## How It Works

1. **Install SDK** - Installs the Rhesis SDK from the repository
2. **Execute Tests** - Runs the test set against your endpoint
3. **Poll for Results** - Waits for the test run to appear and complete
4. **Analyze Results** - Retrieves and analyzes test results
5. **Report Status** - Fails the pipeline if any tests failed

## Artifacts

Test results are automatically uploaded as an artifact named `rhesis-test-results` containing:

- `test-results.json` - Detailed test results

## License

MIT License - see [LICENSE](LICENSE) for details.

## Support

- Documentation: [docs.rhesis.ai](https://docs.rhesis.ai)
- Discord: [discord.rhesis.ai](https://discord.rhesis.ai)
- Email: support@rhesis.ai
