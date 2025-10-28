[![Copier](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/copier-org/copier/master/img/badge/badge-grayscale-inverted-border-orange.json)](https://github.com/copier-org/copier)

# Python Application Template

An opinionated minimal modern Python project template using Copier with best practices and modern tooling.

## Features

- **uv** - Fast Python package installer and dependency manager
- **ruff** - Fast Python linter and formatter
- **pytest** - Testing framework with coverage support
- **pre-commit** - Git hooks for code quality checks
- **typos** - Source code spell checker
- **mypy** - Optional static type checking
- **GitHub Actions** - Optional CI/CD workflow

## Requirements

- Python 3.10+
- [Copier](https://copier.readthedocs.io/)
- [uv](https://docs.astral.sh/uv/)

## Usage

### Create a New Project

```bash
# Install copier if you haven't already
pip install copier

# Or with uv
uv tool install copier

# Create a new project from this template
copier copy gh:dudeperf3ct/python-app-template /path/to/new/project
```

### Answer the Prompts

You'll be asked to provide:

- **project_slug** - Project name (e.g., `my_project`)
- **project_description** - Brief description (default: "")
- **python_version** - Python version: 3.10, 3.11, 3.12, 3.13 (default: "3.12")
- **author_name** - Your name (default: "")
- **author_email** - Your email (default: "")
- **use_github_actions** - Add GitHub Actions CI workflow (default: false)
- **use_mypy** - Add mypy type checking (default: false)
- **license** - Choose a license: MIT, Apache-2.0, or None (default: "MIT")
- **copyright_year** - Copyright year (default: 2025)

### Initialize the Project

```bash
cd /path/to/new/project

# Install dependencies
uv sync

# Install pre-commit hooks
uv run pre-commit install

# Run tests
uv run pytest
```

## Template Structure

```
template/
├── {{ project_slug }}/           # Main package directory
│   ├── __init__.py.jinja
│   └── main.py.jinja
├── tests/                        # Test directory
│   ├── __init__.py.jinja
│   └── test_main.py.jinja
├── .github/workflows/            # Optional GitHub Actions
│   └── ci.yml.jinja
├── .gitignore.jinja
├── .pre-commit-config.yaml.jinja
├── .python-version.jinja
├── pyproject.toml.jinja          # Project configuration
└── README.md.jinja
```

## Configuration

All project configuration is centralized in `pyproject.toml`:

- [`Ruff`](https://github.com/astral-sh/ruff/) - Linting and formatting rules
- [`pytest`](https://github.com/pytest-dev/pytest) - Test discovery and options
- [`Coverage`](https://github.com/pytest-dev/pytest-cov) - Code coverage settings
- [`Typos`](https://github.com/crate-ci/typos) - Spell checker configuration
- [`mypy`](https://github.com/python/mypy) - Type checking settings (if enabled)

## Pre-commit Hooks

The template includes pre-commit hooks that run automatically on commit:

- Standard hooks: Trailing whitespace removal, end-of-file fixer, YAML and TOML validation, large file detection, merge conflict detection, and private key detection
- Ruff linting and formatting
- Typos spell checking
- mypy type checking (if enabled)

## GitHub Actions CI

If enabled, the CI workflow runs on push and pull requests:

- Install dependencies with uv
- Run pre-commit hooks
- Run tests with coverage

## License

This template is released under the MIT License.
