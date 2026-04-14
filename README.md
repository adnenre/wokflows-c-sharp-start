# workflows-c-sharp-starter

Enterprise‑grade GitHub Actions workflows for C#/.NET projects – CI, security scanning, branch automation, conventional commits enforcement, stale management, and automated releases.

## Overview

This repository provides a production‑ready, reusable set of GitHub Actions workflows and configuration files. It implements enterprise best practices to standardise and automate the development lifecycle for any C#/.NET application.

## Features

| Workflow / Config        | Purpose                                                                             |
| ------------------------ | ----------------------------------------------------------------------------------- |
| **Branch linking**       | Automatically creates a branch when an issue is assigned and links it to the issue. |
| **Conventional Commits** | Enforces conventional commit format on pull requests.                               |
| **PR labeling**          | Labels pull requests based on branch name prefixes (e.g., `story/`, `fix/`).        |
| **Stale management**     | Marks and closes inactive issues and pull requests.                                 |
| **CI for .NET**          | Builds, tests, and collects code coverage on every push/PR.                         |
| **CodeQL security scan** | Runs static analysis to detect vulnerabilities.                                     |
| **Automated release**    | Uses semantic-release to version, tag, and publish to NuGet.                        |
| **Dependabot**           | Weekly updates for NuGet packages and GitHub Actions.                               |

## Repository Structure

```bash
workflows-c-sharp-starter/
├── .github/
│ ├── dependabot.yml
│ ├── pr-labeler.yml
│ └── workflows/
│ ├── link-branch-to-issue.yml
│ ├── conventional-commits.yml
│ ├── pr-labeler.yml
│ ├── stale.yml
│ ├── ci-csharp.yml
│ ├── codeql.yml
│ └── release.yml
├── .releaserc.json
└── README.md
```

### 1. Copy the files into your .NET repository

```bash
git clone https://github.com/your-org/workflows-c-sharp-starter.git
cd your-dotnet-project
cp -r ../workflows-c-sharp-starter/.github .
cp ../workflows-c-sharp-starter/.releaserc.json .
```

### 2. Commit and push

```bash
git add .github/ .releaserc.json
git commit -m "chore(ci): add enterprise starter workflows"
git push origin main
```

### 3 Configure secrets (for automatic NuGet publishing)

- Go to Settings → Secrets and variables → Actions in your repository.
- Add a new secret: NUGET_API_KEY with your NuGet.org API key.
- If you do not wish to publish to NuGet, remove the publishCmd line from .releaserc.json.

### 4. Create an issue and assign it

- The `link-branch-to-issue` workflow will automatically create a branch named `story/<issue-number>-<sanitised-title>` and link it to the issue.
- Example: Issue #123 with title `Add PostgreSQL with EF Core migrations` → branch `story/123-add-postgresql-with-ef-core-migrations`.
- The branch is created from your repository’s default branch (e.g., `main` or `develop`).

### 5. Work on the branch and open a pull request

- Clone the branch locally:
  --codebash
  git fetch origin
  git checkout story/123-add-postgresql-with-ef-core-migrations
  --code
- Make your changes, commit using [Conventional Commits](https://www.conventionalcommits.org/), and push.
- Open a pull request against your default branch.

### 6. Watch the automation in action

- **Conventional Commits** – The `conventional-commits` workflow checks that all commit messages in the PR follow the standard. It will block the PR if any commit fails.
- **PR labeling** – The `pr-labeler` workflow adds a label (e.g., `story`, `feature`, `bug`) based on the branch name.
- **CI for .NET** – The `ci-csharp` workflow runs `dotnet build`, `dotnet test`, and collects code coverage. The results are uploaded as an artifact.
- **CodeQL security scan** – The `codeql` workflow performs static analysis and reports any vulnerabilities.

### 7. Merge and release

- After the PR is approved and all checks pass, merge it into your default branch (e.g., `main`).
- The `release` workflow will automatically:
  - Analyse your commit history since the last release.
  - Determine the next semantic version (major/minor/patch).
  - Generate a `CHANGELOG.md` file.
  - Create a Git tag and a GitHub release.
  - Build and pack your .NET project.
  - Push the NuGet package to [nuget.org](https://nuget.org) (requires `NUGET_API_KEY` secret).
- To skip the release step, remove the `publishCmd` from `.releaserc.json`.

## File Descriptions

### `.github/dependabot.yml`

Weekly updates for NuGet packages and GitHub Actions.

### `.github/pr-labeler.yml`

Mapping from branch name patterns to labels (e.g., `story/.*` → `story`).

### `.github/workflows/link-branch-to-issue.yml`

Triggered when an issue is assigned. It:

- Generates a branch name from the issue number and sanitised title.
- Creates the branch from the repository’s default branch.
- Links the branch to the issue using the GitHub API.

### `.github/workflows/conventional-commits.yml`

Uses `CondeNast/conventional-pull-request-action` to validate that all commit messages in a PR follow the [Conventional Commits](https://www.conventionalcommits.org/) specification.

### `.github/workflows/pr-labeler.yml`

Uses `step-security/pr-labeler-action` to automatically label PRs based on the branch name (e.g., branch `story/123-login` gets label `story`).

### `.github/workflows/stale.yml`

Runs daily (1:30 AM UTC). Marks issues/PRs with no activity for 60 days as stale, then closes them after 7 more days of inactivity.

### `.github/workflows/ci-csharp.yml`

CI pipeline for .NET:

- Sets up .NET 8.x
- Restores dependencies
- Builds in Release configuration
- Runs tests with XPlat Code Coverage
- Uploads coverage results as an artifact

### `.github/workflows/codeql.yml`

Runs CodeQL analysis on `main` branch pushes and pull requests. Scheduled to run weekly on Sundays.

### `.github/workflows/release.yml`

Automated release workflow triggered on pushes to `main`. It:

- Builds and packs the .NET project
- Uses `semantic-release` to analyse commits, bump version, generate changelog, create a Git tag, and push the NuGet package to nuget.org.

### `.releaserc.json`

Configuration for `semantic-release`:

- Branch: `main`
- Plugins: commit analyzer, release notes generator, changelog, Git tagging, and NuGet push via `dotnet nuget push`.

## Customisation

| File                       | What you can change                                                |
| -------------------------- | ------------------------------------------------------------------ |
| `ci-csharp.yml`            | `dotnet-version` (e.g., `9.0.x`), test command, coverage collector |
| `link-branch-to-issue.yml` | Branch prefix (change `story/` to `feature/` or `fix/`)            |
| `.releaserc.json`          | Add or remove plugins, change NuGet source                         |
| `pr-labeler.yml`           | Add more branch patterns and corresponding labels                  |

## Contributing

Feel free to open issues or pull requests to improve these workflows. Please follow the [Conventional Commits](https://www.conventionalcommits.org/) specification when committing.

## License

MIT – use freely in personal or enterprise projects.
