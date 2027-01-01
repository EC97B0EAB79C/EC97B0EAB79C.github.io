---
title: Test Python with GitHub Actions
---
GitHub Actions can run your Python tests after each push and for each pull request. The project needs a `requirements.txt` file and tests for pytest.

## Workflow File

Create `.github/workflows/tests.yml`:

```yaml
name: Tests

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v7
      - name: Set up Python
        uses: actions/setup-python@v7
        with:
          python-version: "3.13"
          cache: "pip"
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest
          pip install -r requirements.txt
      - name: Run tests
        run: pytest -v
```

Commit and push the file. The results are in the **Actions** tab of the repository.

## Cache

`cache: "pip"` keeps the download cache of pip between runs. It does not keep the installed packages, so the install step always runs. A change in `requirements.txt` makes a new cache.

## Permissions

Each job gets a token with the name `GITHUB_TOKEN`. The token is for this repository only, and it is not valid after the job. `permissions` limits what it can do. To read the code, `contents: read` is enough.

## Secrets and Environment Variables

1. In the repository, open **Settings > Secrets and variables > Actions**.
2. Select **New repository secret**. Use a name such as `API_KEY`.
3. Give the secret to the step that needs it:
   ```yaml
         - name: Run tests
           run: pytest -v
           env:
             API_KEY: ${{ secrets.API_KEY }}
   ```

Rules for the name of a secret:

- Use only letters, digits, and `_`.
- Do not start with a digit or with `GITHUB_`.
- Upper case and lower case are the same.

For a variable that is not secret, write the value in the `env` block:
```yaml
    env:
      LOG_LEVEL: debug
```
