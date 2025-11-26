---
argument-hint: "[provider] [--template=basic|full]"
description: "Add CI/CD configuration to existing project"
model: claude-opus-4-5-20251101
allowed-tools: ["Bash", "Read", "Write", "Edit", "Glob", "Grep", "AskUserQuestion"]
---

**If `$ARGUMENTS` is empty or not provided:**

Add CI/CD configuration to the current project.

**Usage:** `/add-ci [provider] [options]`

**Examples:**

- `/add-ci` - Interactive CI setup
- `/add-ci github` - GitHub Actions
- `/add-ci gitlab` - GitLab CI
- `/add-ci --template=full` - Comprehensive CI pipeline
- `/add-ci github --docker` - Include Docker build

**Workflow:**

1. Detect project type and existing config
2. Select CI provider
3. Generate workflow configuration
4. Add necessary scripts
5. Validate configuration

Proceed with interactive CI setup.

---

**If `$ARGUMENTS` is provided:**

Add CI configuration for specified provider.

## Configuration

Parse arguments:

- **Provider**: github, gitlab, circleci, jenkins, azure
- **--template**: basic, standard, full
- **--docker**: Include Docker build/push
- **--deploy**: Add deployment stage
- **--matrix**: Multi-version testing

## Steps

### 1. Detect Project Type

```bash
# Check for project files
ls package.json go.mod Cargo.toml pyproject.toml requirements.txt 2>/dev/null

# Check existing CI
ls .github/workflows/ .gitlab-ci.yml .circleci/ Jenkinsfile 2>/dev/null
```

Project detection results:

| File | Type | Build Command | Test Command |
| ---- | ---- | ------------- | ------------ |
| package.json | Node.js | npm run build | npm test |
| go.mod | Go | go build ./... | go test ./... |
| Cargo.toml | Rust | cargo build | cargo test |
| pyproject.toml | Python | - | pytest |

### 2. Check Existing Scripts

```bash
# Node.js
cat package.json | jq '.scripts'

# Check for test framework
ls jest.config.* vitest.config.* pytest.ini 2>/dev/null
```

### 3. Select Provider

If not specified:

```text
CI/CD Provider Selection

Detected: No existing CI configuration

Available providers:

1. GitHub Actions (recommended for GitHub repos)
2. GitLab CI
3. CircleCI
4. Jenkins
5. Azure Pipelines

Select [1-5]:
```

### 4. Generate GitHub Actions

**Basic template (.github/workflows/ci.yml):**

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Test
        run: npm test

      - name: Build
        run: npm run build
```

**Standard template (with caching and artifacts):**

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage/

  build:
    runs-on: ubuntu-latest
    needs: [lint, test]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/
```

**Full template (with matrix, Docker, deploy):**

```yaml
name: CI/CD

on:
  push:
    branches: [main, develop]
    tags: ['v*']
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
      - run: npm ci
      - run: npm test

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: dist
          path: dist/

  docker:
    runs-on: ubuntu-latest
    needs: build
    if: github.event_name != 'pull_request'
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/metadata-action@v5
        id: meta
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
      - uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    runs-on: ubuntu-latest
    needs: docker
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - name: Deploy to production
        run: echo "Add deployment steps here"
```

### 5. Generate Go CI

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      - name: Lint
        uses: golangci/golangci-lint-action@v4
        with:
          version: latest

      - name: Test
        run: go test -v -race -coverprofile=coverage.out ./...

      - name: Build
        run: go build -v ./...
```

### 6. Generate Python CI

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.10', '3.11', '3.12']

    steps:
      - uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -e ".[dev]"

      - name: Lint with ruff
        run: ruff check .

      - name: Type check with mypy
        run: mypy src/

      - name: Test with pytest
        run: pytest --cov=src tests/
```

### 7. Generate GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - build
  - deploy

variables:
  NODE_VERSION: "20"

cache:
  paths:
    - node_modules/

lint:
  stage: lint
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - npm run lint

test:
  stage: test
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

build:
  stage: build
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/

deploy:
  stage: deploy
  script:
    - echo "Deploy to production"
  only:
    - main
  when: manual
```

### 8. Add Supporting Files

**Dockerfile (if --docker):**

```dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY package*.json ./
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**.dockerignore:**

```text
node_modules
dist
.git
.github
*.md
*.log
.env*
coverage
```

### 9. Validate Configuration

```bash
# Validate GitHub Actions syntax
actionlint .github/workflows/*.yml 2>/dev/null

# Check for common issues
# - Missing required fields
# - Invalid action versions
# - Deprecated syntax
```

### 10. Generate Summary

```text
CI/CD Configuration Added

Provider: GitHub Actions
Template: standard
Files created:

- .github/workflows/ci.yml

Pipeline stages:

1. Lint - ESLint checks
2. Test - Vitest with coverage
3. Build - TypeScript compilation

Triggers:

- Push to main, develop
- Pull requests to main

Next Steps:

1. Review .github/workflows/ci.yml
2. Commit and push changes
3. Check Actions tab on GitHub

Optional enhancements:

- Add --docker for container builds
- Add --deploy for deployment stage
- Add --matrix for multi-version testing
```

## Provider Comparison

| Feature | GitHub Actions | GitLab CI | CircleCI |
| ------- | -------------- | --------- | -------- |
| Free tier | 2000 min/mo | 400 min/mo | 6000 min/mo |
| Config file | .github/workflows/ | .gitlab-ci.yml | .circleci/config.yml |
| Matrix builds | Yes | Yes | Yes |
| Docker support | Native | Native | Native |
| Caching | actions/cache | Built-in | Built-in |

## Notes

- Respects existing CI configuration
- Uses latest stable action versions
- Includes caching for faster builds
- Follows provider best practices
- Security-conscious defaults
