# CLAUDE.md - AI Assistant Guide for Anthropic Cookbook

This document provides comprehensive guidance for AI assistants working with the Anthropic Cookbook repository. It covers codebase structure, development workflows, conventions, and best practices.

**Last Updated:** 2025-11-14

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Repository Structure](#repository-structure)
3. [Development Environment](#development-environment)
4. [Code Conventions and Standards](#code-conventions-and-standards)
5. [Working with Notebooks](#working-with-notebooks)
6. [Testing and Validation](#testing-and-validation)
7. [Git Workflow](#git-workflow)
8. [CI/CD and Automation](#cicd-and-automation)
9. [Common Tasks and Workflows](#common-tasks-and-workflows)
10. [Troubleshooting](#troubleshooting)

---

## Repository Overview

### Purpose
The Anthropic Cookbook is an educational repository containing code examples and guides for developers building with Claude. It provides copy-able code snippets and best practices across various use cases.

### Key Characteristics
- **Primary format**: Jupyter notebooks (.ipynb) with preserved outputs for educational value
- **Language**: Python 3.11+
- **Target audience**: Developers learning to integrate Claude into their applications
- **Repository size**: ~342MB with 52 notebooks, 30 Python files, 22 markdown files

### Core Philosophy
- One concept per notebook
- Self-contained examples with minimal dependencies
- Clear progression from simple to complex
- Outputs preserved to show expected results
- Security-first approach (no hardcoded secrets)

---

## Repository Structure

### Top-Level Directories

```
anthropic-cookbook/
├── skills/                      # In-depth guides for specific capabilities
│   ├── classification/          # Text/data classification techniques
│   ├── contextual-embeddings/   # Advanced RAG with contextual embeddings
│   ├── retrieval_augmented_generation/  # RAG implementation
│   ├── summarization/           # Text summarization techniques
│   ├── text_to_sql/            # Natural language to SQL
│   └── [skill]/
│       ├── README.md           # Overview and contents
│       ├── guide.ipynb         # Main tutorial notebook
│       ├── data/               # Example datasets and results
│       └── evaluation/         # Promptfoo evaluation suite
│
├── tool_use/                    # Tool integration examples (8 notebooks)
│   ├── calculator_tool.ipynb
│   ├── customer_service_agent.ipynb
│   └── ...
│
├── multimodal/                  # Vision and multimodal capabilities (5 notebooks)
│   ├── getting_started_with_vision.ipynb
│   ├── best_practices_for_vision.ipynb
│   └── ...
│
├── patterns/                    # Agent design patterns
│   ├── agents/                 # Orchestrator-workers, evaluator-optimizer
│   └── prompts/                # Reusable prompt templates
│
├── third_party/                 # Partner integrations (9 integrations)
│   ├── Pinecone/
│   ├── VoyageAI/
│   └── ...
│
├── misc/                        # Miscellaneous examples (17 notebooks)
│   ├── prompt_caching.ipynb
│   ├── building_evals.ipynb
│   └── ...
│
├── extended_thinking/           # Extended thinking feature demos
├── finetuning/                  # Finetuning examples
├── observability/               # Usage and cost tracking
│
├── .github/workflows/           # CI/CD automation
├── .claude/commands/            # Claude Code slash commands
├── scripts/                     # Validation and automation scripts
├── images/                      # Image assets
└── anthropic_cookbook/          # Dummy Python package for build system
```

### Skills Directory Pattern

Each skill follows a consistent structure:

```
skills/{skill_name}/
├── README.md              # Brief overview and contents listing
├── guide.ipynb            # Main tutorial notebook (always named "guide.ipynb")
├── data/                  # Example data and results
│   ├── train.tsv
│   ├── test.tsv
│   ├── results.csv
│   └── vector_db.pkl
└── evaluation/            # Evaluation suite using Promptfoo
    ├── README.md          # Evaluation setup instructions
    ├── promptfooconfig.yaml  # Promptfoo configuration
    ├── prompts.py         # Prompt definitions for testing
    ├── dataset.csv        # Test dataset
    └── tests/             # Pytest tests (for text_to_sql)
```

### Third-Party Integration Pattern

```
third_party/{Partner}/
├── README.md              # Partner overview and setup
└── {use_case}.ipynb       # Integration example notebook
```

---

## Development Environment

### Prerequisites

- **Python**: 3.11 or 3.12 (not 3.13)
- **Package Manager**: `uv` (recommended) or `pip`
- **API Key**: Anthropic API key from https://console.anthropic.com/settings/keys

### Quick Setup

```bash
# 1. Install uv (recommended)
curl -LsSf https://astral.sh/uv/install.sh | sh
# OR: brew install uv

# 2. Install dependencies
uv sync --all-extras

# 3. Install pre-commit hooks
uv run pre-commit install

# 4. Set up environment variables
cp .env.example .env
# Edit .env and add your ANTHROPIC_API_KEY
```

### Alternative Setup (pip)

```bash
pip install -e ".[dev]"
pre-commit install
```

### Core Dependencies

**Runtime** (from pyproject.toml):
- `anthropic>=0.39.0` - Anthropic API client
- `jupyter>=1.1.1` - Jupyter notebook environment
- `ipykernel>=6.29.5` - IPython kernel
- `notebook>=7.2.2` - Notebook server
- `numpy>=1.26.4` - Numerical computing
- `pandas>=2.2.3` - Data manipulation

**Development**:
- `ruff>=0.7.0` - Fast Python linter and formatter
- `pytest>=8.3.3` - Testing framework
- `nbval>=0.11.0` - Notebook validation
- `pre-commit>=3.8.0` - Pre-commit hook framework
- `nbconvert>=7.16.0` - Notebook execution for testing
- `papermill>=2.6.0` - Notebook parameterization

### Environment Variables

Create a `.env` file (never commit this):

```bash
# Required
ANTHROPIC_API_KEY=sk-ant-api03-...

# Optional: Default model for testing (recommended for cost savings)
CLAUDE_MODEL=claude-3-5-haiku-latest

# Optional: Test mode settings
TEST_MODE=true
MAX_TOKENS=10

# Optional: Verbose output for debugging
DEBUG=false
```

---

## Code Conventions and Standards

### Naming Conventions

- **Directories**: lowercase with underscores (`retrieval_augmented_generation`)
- **Notebooks**: lowercase with underscores (`getting_started_with_vision.ipynb`)
- **Python files**: lowercase with underscores
- **Main tutorial**: Always named `guide.ipynb` in skills directories
- **Branch names**: `<username>/<feature-description>` (e.g., `alice/add-rag-example`)

### Git Commit Convention

Use **Conventional Commits** format:

```
<type>(<scope>): <subject>

Types:
  feat     - New feature
  fix      - Bug fix
  docs     - Documentation
  style    - Formatting (no code change)
  refactor - Code restructuring
  test     - Tests
  chore    - Maintenance
  ci       - CI/CD changes

Examples:
  feat(skills): add text-to-sql notebook
  fix(api): use environment variable for API key
  docs(readme): update installation instructions
  refactor(evaluation): simplify prompt definitions
```

### Python Code Standards

#### Ruff Configuration

From `pyproject.toml`:

```toml
[tool.ruff]
line-length = 100
target-version = "py311"
extend-include = ["*.ipynb"]
select = ["E", "F", "I", "W", "UP", "S", "B"]
ignore = ["E501", "S101"]  # Line too long, assert used (ok in tests)

[tool.ruff.per-file-ignores]
"*.ipynb" = ["E402", "E501", "F401", "F811"]
# Allow: imports mid-file, long lines, unused imports, redefinitions
```

#### Code Quality Rules

1. **API Keys and Secrets**:
   ```python
   # ✅ CORRECT
   import os
   api_key = os.environ.get("ANTHROPIC_API_KEY")
   client = anthropic.Anthropic(api_key=api_key)

   # OR (Anthropic client auto-reads ANTHROPIC_API_KEY)
   client = anthropic.Anthropic()

   # ❌ NEVER DO THIS
   api_key = "sk-ant-api03-..."  # Hardcoded secret
   ```

2. **Model References**:
   ```python
   # ✅ PREFERRED - Use model aliases for maintainability
   model = "claude-3-5-haiku-latest"
   model = "claude-3-5-sonnet-latest"

   # ✅ ACCEPTABLE - Specific versions (may become deprecated)
   model = "claude-3-5-haiku-20241022"

   # ❌ DEPRECATED - Old versions
   model = "claude-3-opus-20240229"  # Use latest instead
   model = "claude-2.1"  # Deprecated
   ```

3. **Error Handling**:
   ```python
   # ✅ Include error handling in examples
   try:
       response = client.messages.create(...)
   except anthropic.APIError as e:
       print(f"API error: {e}")
   ```

4. **Imports**:
   - Import `anthropic` library
   - Use `os` for environment variables
   - Group imports: stdlib, third-party, local
   - Notebooks can have imports mid-file (E402 ignored)

5. **Documentation**:
   - Use docstrings for Python functions
   - Add inline comments for complex logic
   - Use markdown cells in notebooks for explanations

### Security Best Practices

1. **Never commit**:
   - API keys
   - `.env` files
   - Secrets or credentials
   - Personal data

2. **Always use**:
   - Environment variables (`os.environ.get()`)
   - `.env.example` for templates (no real values)
   - `.gitignore` patterns for sensitive files

3. **Validation**:
   - Scripts automatically check for hardcoded secrets
   - Pre-commit hooks prevent accidental commits
   - CI/CD validates all PRs

---

## Working with Notebooks

### Notebook Structure

Every notebook should follow this structure:

1. **Title Cell** (Markdown)
   - Clear, descriptive title
   - Brief (1-2 sentence) description

2. **Introduction** (Markdown)
   - What the notebook demonstrates
   - Why this is useful
   - Real-world use cases
   - Prerequisites

3. **Setup and Configuration** (Markdown + Code)
   - Environment setup instructions
   - Required API keys
   - Dependencies
   ```python
   import anthropic
   import os

   client = anthropic.Anthropic()  # Auto-reads ANTHROPIC_API_KEY
   ```

4. **Step-by-Step Tutorial** (Alternating Markdown + Code)
   - Clear explanations between code cells
   - Progressively build complexity
   - Show outputs for each step
   - Explain the "why" not just the "what"

5. **Advanced Techniques** (Optional)
   - Building on basics
   - Performance optimization
   - Edge cases

6. **Evaluation/Testing** (Optional)
   - How to measure performance
   - Expected results
   - Comparison metrics

7. **Next Steps** (Markdown)
   - Related examples
   - Links to documentation
   - Suggested improvements

### Notebook Best Practices

1. **Keep outputs**:
   - Outputs are intentionally committed
   - They show expected results to users
   - Clear notebooks before committing if outputs contain sensitive data

2. **One concept per notebook**:
   - Focus on a single technique or pattern
   - Link to other notebooks for related concepts
   - Keep scope manageable

3. **Test execution**:
   - Run notebook top to bottom before committing
   - Ensure all cells execute without errors
   - Use minimal token limits to reduce API costs

4. **Minimize API calls**:
   ```python
   # ✅ Use small token limits for examples
   response = client.messages.create(
       model="claude-3-5-haiku-latest",
       max_tokens=100,  # Small limit for demonstration
       messages=[...]
   )
   ```

5. **Clear explanations**:
   - Markdown cells between code cells
   - Explain what code does and why
   - Include expected outputs as markdown when helpful

6. **Error handling**:
   - Show proper error handling patterns
   - Validate inputs
   - Provide helpful error messages

### Editing Notebooks

When modifying notebooks:

1. **Use Jupyter interface**:
   ```bash
   uv run jupyter notebook
   # OR: jupyter notebook
   ```

2. **Validate after changes**:
   ```bash
   # Check structure
   uv run python scripts/validate_notebooks.py

   # Format code
   uv run ruff format path/to/notebook.ipynb

   # Lint code
   uv run ruff check path/to/notebook.ipynb --fix
   ```

3. **Test execution**:
   ```bash
   uv run jupyter nbconvert --to notebook \
     --execute path/to/notebook.ipynb \
     --ExecutePreprocessor.kernel_name=python3 \
     --output test_output.ipynb
   ```

---

## Testing and Validation

### Pre-commit Hooks

Configured in `.pre-commit-config.yaml`:

1. **Ruff** (v0.12.12) - Linting and formatting
2. **Notebook validation** - Structural checks

Run manually:
```bash
# Run on all files
uv run pre-commit run --all-files

# Run on specific files
uv run pre-commit run --files path/to/file.ipynb
```

### Validation Scripts

#### 1. Simple Validation (`scripts/validate_notebooks.py`)

Quick checks for common issues:
```bash
uv run python scripts/validate_notebooks.py
```

Checks:
- Empty cells
- Error outputs in notebooks
- Basic structure

#### 2. Comprehensive Validation (`scripts/validate_all_notebooks.py`)

Advanced validation with auto-fixing (787 lines):
```bash
uv run python scripts/validate_all_notebooks.py

Options:
  --fix              Auto-fix issues where possible
  --interactive      Prompt before fixing
  --dashboard        Generate HTML dashboard
  --export-issues    Export to GitHub issues
  --checkpoint       Save progress
```

Checks:
- Deprecated model usage
- Hardcoded API keys
- Error outputs
- Execution failures
- Model currency
- Security patterns

Features:
- Progressive validation with checkpoints
- Issue categorization
- Auto-fixing capabilities
- Dashboard generation
- State persistence

### Claude Code Slash Commands

Available in both local development and CI:

```bash
# Comprehensive notebook review
/notebook-review path/to/notebook.ipynb

# Validate Claude model usage
/model-check

# Check links in files
/link-review path/to/file.md
```

Command definitions in `.claude/commands/`:
- `notebook-review.md` - Code quality, structure, security
- `model-check.md` - Model validation
- `link-review.md` - Link quality checks

### Evaluation Framework (Promptfoo)

Each skill has an evaluation suite:

```
skills/{skill}/evaluation/
├── README.md                 # Setup instructions
├── promptfooconfig.yaml      # Promptfoo configuration
├── prompts.py                # Prompt definitions
├── dataset.csv               # Test cases
└── vectordb.py               # Utilities (if needed)
```

Running evaluations:
```bash
cd skills/{skill}/evaluation

# Install promptfoo
npm install -g promptfoo

# Run evaluation
promptfoo eval

# View results
promptfoo view
```

Configuration example:
```yaml
prompts:
  - file://prompts.py:prompt_function

providers:
  - anthropic:messages:claude-3-5-sonnet-latest

tests:
  - vars:
      question: "What is the capital of France?"
    assert:
      - type: contains
        value: "Paris"
```

### Text-to-SQL Testing (Pytest)

Special case for `skills/text_to_sql/`:

```bash
cd skills/text_to_sql/evaluation

# Run all tests
uv run pytest tests/

# Run specific test
uv run pytest tests/test_basic_queries.py
```

---

## Git Workflow

### Branch Management

Working on feature branch: `claude/claude-md-mhy6syi9xbh3ojqx-01Fzhg3mcJSQ8o2wVKtQZdQz`

1. **Create feature branch**:
   ```bash
   git checkout -b <your-name>/<feature-description>
   # Example: git checkout -b alice/add-rag-example
   ```

2. **Check current branch**:
   ```bash
   git branch --show-current
   ```

3. **Keep branch updated**:
   ```bash
   git fetch origin main
   git merge origin/main
   # OR: git pull origin main
   ```

### Making Changes

1. **Make edits**
2. **Validate changes**:
   ```bash
   uv run ruff check . --fix
   uv run ruff format .
   uv run python scripts/validate_notebooks.py
   ```

3. **Stage changes**:
   ```bash
   git add path/to/changed/files
   ```

4. **Commit** (pre-commit hooks run automatically):
   ```bash
   git commit -m "feat(skills): add new RAG example"
   ```

5. **Push to remote**:
   ```bash
   # IMPORTANT: Use -u flag for first push to branch
   git push -u origin <branch-name>

   # Subsequent pushes
   git push
   ```

### Git Push Best Practices

**CRITICAL**: Branch names must start with `claude/` and match session ID to avoid 403 errors.

- Always use: `git push -u origin <branch-name>`
- Retry on network failures with exponential backoff:
  - 1st retry: wait 2s
  - 2nd retry: wait 4s
  - 3rd retry: wait 8s
  - 4th retry: wait 16s
  - Give up after 4 retries

Example retry logic:
```bash
for i in 1 2 3 4; do
  if git push -u origin my-branch; then
    break
  fi
  sleep $((2 ** i))
done
```

### Git Fetch/Pull Best Practices

- Prefer specific branches: `git fetch origin <branch-name>`
- Use same retry logic as push for network failures
- For pulls: `git pull origin <branch-name>`

### Pull Request Guidelines

1. **PR Title**: Use conventional commit format
   ```
   feat(skills): add contextual embeddings guide
   ```

2. **PR Description** should include:
   - **What**: Summary of changes
   - **Why**: Motivation and context
   - **How**: Implementation approach
   - **Testing**: How to test the changes
   - **Related Issues**: Link to issues (e.g., "Closes #123")

3. **Keep PRs focused**: One feature or fix per PR

4. **Respond to feedback**: Address review comments promptly

5. **Ensure CI passes**: All checks must be green

### Commit Best Practices

- **Atomic commits**: One logical change per commit
- **Clear messages**: Describe what and why
- **Reference issues**: Use "Closes #123" or "Fixes #456"
- **Keep history clean**: Use meaningful commit messages

---

## CI/CD and Automation

### GitHub Actions Workflows

Located in `.github/workflows/`:

#### 1. `notebook-quality.yml` (Core Quality Checks)

**Trigger**: PRs and pushes to main affecting `skills/**/*.ipynb`

**Steps**:
1. Ruff linting and formatting
2. Structure validation
3. Conditional notebook execution:
   - **Maintainers**: Full API testing
   - **External contributors**: Mock testing (cost savings)

**Usage**:
```yaml
on:
  pull_request:
    paths:
      - 'skills/**/*.ipynb'
  push:
    branches: [main]
    paths:
      - 'skills/**/*.ipynb'
```

#### 2. `claude-notebook-review.yml` (AI-Powered Review)

**Trigger**: PRs

**Uses**: `anthropics/claude-code-action@v1`

**Runs**: `/notebook-review` slash command

**Checks**:
- Model usage validation
- Code quality
- Security patterns
- Notebook structure

#### 3. `claude-model-check.yml` (Model Validation)

**Trigger**: PRs

**Runs**: `/model-check` slash command

**Validates**:
- Current public models
- Deprecated models
- Model aliases

#### 4. `claude-link-review.yml` (Link Validation)

**Trigger**: PRs with changed files

**Runs**: `/link-review` slash command

**Checks**:
- Broken links
- Outdated URLs
- Link quality

#### 5. `links.yml` (Lychee Link Checker)

**Trigger**: Weekly schedule + PRs

**Tool**: Lychee link checker

**Configuration**: `lychee.toml`

**Features**:
- Converts notebooks to markdown
- Caches results (1 day)
- Excludes API endpoints
- Accepts 403/429 status codes

### CI Environment

**Package Manager**: `uv` (faster than pip)

**Python Version**: 3.11

**Dependency Installation**:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv sync --all-extras
```

**Artifact Uploads**:
- Test outputs
- Validation reports
- Execution logs

### Link Checker Configuration

From `lychee.toml`:
```toml
timeout = 30
max_retries = 3
cache = true
max_cache_age = "1d"

# Accept these status codes
accept = [200, 403, 429]

# Exclude patterns
exclude = [
    "https://api.anthropic.com",
    "http://localhost",
    "https://console.anthropic.com"
]

# Skip code blocks in notebooks
skip_code_blocks = true
```

---

## Common Tasks and Workflows

### Task 1: Adding a New Notebook

1. **Choose location**:
   - Skills: `skills/{skill_name}/guide.ipynb`
   - Tool use: `tool_use/{tool_name}.ipynb`
   - Misc: `misc/{description}.ipynb`

2. **Create notebook**:
   ```bash
   uv run jupyter notebook
   # Create new notebook in appropriate directory
   ```

3. **Follow structure** (see [Working with Notebooks](#working-with-notebooks))

4. **Test locally**:
   ```bash
   # Validate
   uv run python scripts/validate_notebooks.py

   # Format
   uv run ruff format path/to/new_notebook.ipynb

   # Execute
   uv run jupyter nbconvert --to notebook --execute \
     path/to/new_notebook.ipynb \
     --output test_output.ipynb
   ```

5. **Commit and push**:
   ```bash
   git add path/to/new_notebook.ipynb
   git commit -m "feat(category): add new notebook description"
   git push -u origin your-branch-name
   ```

### Task 2: Adding a New Skill

1. **Create directory structure**:
   ```bash
   mkdir -p skills/new_skill/{data,evaluation}
   cd skills/new_skill
   ```

2. **Create files**:
   ```bash
   touch README.md guide.ipynb
   cd evaluation
   touch README.md promptfooconfig.yaml prompts.py dataset.csv
   ```

3. **README.md template**:
   ```markdown
   # Skill Name

   Brief description of the skill and its use cases.

   ## Contents

   - `guide.ipynb` - Main tutorial notebook
   - `data/` - Example datasets
   - `evaluation/` - Promptfoo evaluation suite

   ## Getting Started

   1. Set up your environment (see root README.md)
   2. Open `guide.ipynb` in Jupyter
   3. Follow the step-by-step tutorial

   ## Evaluation

   See `evaluation/README.md` for instructions on running evaluations.
   ```

4. **Create guide.ipynb** following [notebook structure](#notebook-structure)

5. **Set up evaluation** (see Task 4)

6. **Update root README.md** with link to new skill

### Task 3: Updating a Notebook

1. **Open notebook**:
   ```bash
   uv run jupyter notebook path/to/notebook.ipynb
   ```

2. **Make changes**:
   - Update code cells
   - Update markdown explanations
   - Re-run all cells (Kernel → Restart & Run All)

3. **Validate**:
   ```bash
   uv run ruff format path/to/notebook.ipynb
   uv run python scripts/validate_notebooks.py
   ```

4. **Use Claude Code slash commands**:
   ```bash
   /notebook-review path/to/notebook.ipynb
   /model-check
   ```

5. **Commit**:
   ```bash
   git add path/to/notebook.ipynb
   git commit -m "fix(category): description of changes"
   git push
   ```

### Task 4: Setting Up Promptfoo Evaluation

1. **Install Promptfoo**:
   ```bash
   npm install -g promptfoo
   ```

2. **Create evaluation directory**:
   ```bash
   cd skills/{skill_name}
   mkdir evaluation
   cd evaluation
   ```

3. **Create `promptfooconfig.yaml`**:
   ```yaml
   description: "Evaluation for {skill_name}"

   prompts:
     - file://prompts.py:main_prompt

   providers:
     - anthropic:messages:claude-3-5-sonnet-latest

   tests:
     - vars:
         input: "test input"
       assert:
         - type: contains
           value: "expected output"

   # Optional: custom evaluators
   defaultTest:
     assert:
       - type: python
         value: file://evaluator.py:evaluate
   ```

4. **Create `prompts.py`**:
   ```python
   def main_prompt(vars):
       """Main prompt function for evaluation."""
       return f"""Your prompt template here:

       Input: {vars['input']}

       Task: Describe the task...
       """
   ```

5. **Create `dataset.csv`**:
   ```csv
   input,expected_output
   "test case 1","expected result 1"
   "test case 2","expected result 2"
   ```

6. **Create `README.md`**:
   ```markdown
   # Evaluation Suite

   This directory contains the Promptfoo evaluation suite for {skill_name}.

   ## Setup

   1. Install Promptfoo: `npm install -g promptfoo`
   2. Set ANTHROPIC_API_KEY: `export ANTHROPIC_API_KEY=sk-ant-...`

   ## Running Evaluations

   ```bash
   promptfoo eval
   promptfoo view
   ```

   ## Configuration

   - `promptfooconfig.yaml` - Main configuration
   - `prompts.py` - Prompt definitions
   - `dataset.csv` - Test cases
   ```

7. **Run evaluation**:
   ```bash
   export ANTHROPIC_API_KEY=sk-ant-...
   promptfoo eval
   promptfoo view
   ```

### Task 5: Updating Model References

When Claude releases new models:

1. **Find deprecated models**:
   ```bash
   # Use comprehensive validation script
   uv run python scripts/validate_all_notebooks.py

   # OR use grep
   grep -r "claude-3-opus-20240229" skills/
   ```

2. **Update to latest aliases**:
   ```python
   # Replace specific versions with -latest aliases
   # OLD: "claude-3-5-sonnet-20241022"
   # NEW: "claude-3-5-sonnet-latest"
   ```

3. **Test affected notebooks**:
   ```bash
   uv run jupyter nbconvert --to notebook --execute \
     path/to/notebook.ipynb \
     --output test_output.ipynb
   ```

4. **Run model check**:
   ```bash
   /model-check
   ```

5. **Commit changes**:
   ```bash
   git add .
   git commit -m "chore: update to latest Claude model aliases"
   git push
   ```

### Task 6: Fixing Security Issues

When hardcoded secrets are detected:

1. **Identify issues**:
   ```bash
   uv run python scripts/validate_all_notebooks.py
   ```

2. **Replace with environment variables**:
   ```python
   # BEFORE
   api_key = "sk-ant-api03-..."

   # AFTER
   import os
   api_key = os.environ.get("ANTHROPIC_API_KEY")
   ```

3. **Update .env.example** if needed

4. **Add to .gitignore** if new secret type:
   ```bash
   echo "*.secret" >> .gitignore
   ```

5. **Clear git history** if secret was committed:
   ```bash
   # Contact repository maintainers
   # Do NOT push secrets to remote
   ```

6. **Rotate compromised secrets**:
   - Generate new API key at https://console.anthropic.com/settings/keys
   - Update local `.env` file
   - Inform team if enterprise key

### Task 7: Running Full Quality Check

Before submitting a PR:

1. **Format code**:
   ```bash
   uv run ruff format .
   ```

2. **Lint code**:
   ```bash
   uv run ruff check . --fix
   ```

3. **Validate notebooks**:
   ```bash
   uv run python scripts/validate_notebooks.py
   ```

4. **Run pre-commit checks**:
   ```bash
   uv run pre-commit run --all-files
   ```

5. **Test notebook execution** (sample):
   ```bash
   uv run jupyter nbconvert --to notebook --execute \
     skills/classification/guide.ipynb \
     --output test_output.ipynb
   ```

6. **Use Claude Code commands**:
   ```bash
   /notebook-review path/to/changed.ipynb
   /model-check
   /link-review README.md
   ```

7. **Check git status**:
   ```bash
   git status
   git diff
   ```

8. **Commit and push**:
   ```bash
   git add .
   git commit -m "feat(skills): add comprehensive example"
   git push -u origin your-branch-name
   ```

### Task 8: Creating a Pull Request

1. **Ensure branch is up to date**:
   ```bash
   git fetch origin main
   git merge origin main
   ```

2. **Push changes**:
   ```bash
   git push -u origin your-branch-name
   ```

3. **Create PR** (using GitHub CLI or web interface):
   ```bash
   gh pr create --title "feat(skills): add new example" \
     --body "## Summary
   Added new example demonstrating...

   ## Changes
   - Created new notebook in skills/
   - Added evaluation suite
   - Updated README

   ## Testing
   - Ran local validation
   - Tested notebook execution
   - Verified outputs

   ## Related Issues
   Closes #123"
   ```

4. **Monitor CI checks**:
   - Watch GitHub Actions results
   - Address any failures
   - Respond to Claude's automated reviews

5. **Respond to feedback**:
   - Address reviewer comments
   - Make requested changes
   - Re-request review when ready

---

## Troubleshooting

### Issue: Pre-commit hooks failing

**Symptoms**: `git commit` fails with ruff or validation errors

**Solution**:
```bash
# Format code
uv run ruff format .

# Fix linting issues
uv run ruff check . --fix

# Validate notebooks
uv run python scripts/validate_notebooks.py

# Try commit again
git commit -m "your message"
```

### Issue: Notebook execution fails

**Symptoms**: `nbconvert --execute` fails with errors

**Common causes**:
1. Missing dependencies
2. Invalid API key
3. Network issues
4. Hardcoded paths

**Solution**:
```bash
# Check dependencies
uv sync --all-extras

# Verify API key
echo $ANTHROPIC_API_KEY
# OR: cat .env | grep ANTHROPIC_API_KEY

# Check for hardcoded paths
grep -n "C:\\" notebook.ipynb  # Windows paths
grep -n "/Users/" notebook.ipynb  # Mac paths
grep -n "/home/" notebook.ipynb  # Linux paths

# Run notebook interactively to debug
uv run jupyter notebook path/to/notebook.ipynb
# Execute cells one by one to find issue
```

### Issue: API rate limits or quota exceeded

**Symptoms**: API calls fail with 429 or quota errors

**Solution**:
```bash
# Use Haiku for testing (faster, cheaper)
export CLAUDE_MODEL=claude-3-5-haiku-latest

# Reduce token limits in code
max_tokens=100  # Instead of 4096

# Use TEST_MODE for validation
export TEST_MODE=true
export MAX_TOKENS=10

# Wait and retry
sleep 60
# Try again
```

### Issue: Git push fails with 403

**Symptoms**: `git push` returns 403 Forbidden

**Common causes**:
1. Branch name doesn't start with `claude/`
2. Branch name doesn't match session ID
3. Network issues

**Solution**:
```bash
# Check branch name
git branch --show-current

# Rename branch if needed
git branch -m claude/your-feature-name-sessionid

# Push with retry logic
for i in 1 2 3 4; do
  if git push -u origin $(git branch --show-current); then
    break
  fi
  echo "Retry $i failed, waiting $((2 ** i)) seconds..."
  sleep $((2 ** i))
done
```

### Issue: Ruff finding too many issues

**Symptoms**: `ruff check` reports many E402, F401 errors in notebooks

**Solution**:
```bash
# These are usually expected in notebooks and are ignored
# Check pyproject.toml configuration

# For notebooks, these are auto-ignored:
# E402 - Module level import not at top
# E501 - Line too long
# F401 - Unused import
# F811 - Redefinition of variable

# If issues persist:
uv run ruff check path/to/notebook.ipynb --fix

# Manual fix if needed
uv run jupyter notebook path/to/notebook.ipynb
# Clean up the reported issues
```

### Issue: Model validation failing

**Symptoms**: `/model-check` or CI reports deprecated models

**Solution**:
```bash
# Find all model references
grep -r "claude-" skills/ --include="*.ipynb" --include="*.py"

# Check current models at:
# https://docs.anthropic.com/en/docs/about-claude/models/overview

# Update to latest aliases
# Replace: claude-3-5-sonnet-20241022
# With: claude-3-5-sonnet-latest

# Use validation script with auto-fix
uv run python scripts/validate_all_notebooks.py --fix
```

### Issue: Link checker reporting broken links

**Symptoms**: `lychee` or `/link-review` finds broken URLs

**Solution**:
```bash
# Run lychee locally
curl -sSLf https://github.com/lycheeverse/lychee/releases/download/v0.13.0/lychee-x86_64-unknown-linux-gnu.tar.gz | tar -xz
./lychee --config lychee.toml README.md

# Check if links are temporarily down
curl -I https://example.com/broken-link

# Update links in files
# Use search and replace in your editor

# If false positive, add to lychee.toml excludes:
echo "    \"https://problematic-domain.com\"," >> lychee.toml
```

### Issue: Validation script false positives

**Symptoms**: `validate_all_notebooks.py` reports issues that aren't real

**Solution**:
```bash
# Run in interactive mode
uv run python scripts/validate_all_notebooks.py --interactive

# Review each issue before fixing
# Choose to skip false positives

# If pattern is wrong, update the script
# (requires understanding Python regex)

# Report issue to maintainers
gh issue create --title "Validation false positive" \
  --body "Describe the false positive..."
```

### Issue: Environment variables not loading

**Symptoms**: `ANTHROPIC_API_KEY` not found

**Solution**:
```bash
# Check .env file exists
ls -la .env

# If not, copy from example
cp .env.example .env

# Edit and add your key
nano .env
# OR: echo "ANTHROPIC_API_KEY=sk-ant-..." >> .env

# Load environment variables
source .env  # Some shells
export $(cat .env | xargs)  # Alternative

# Verify
echo $ANTHROPIC_API_KEY

# In Jupyter, restart kernel after changing .env
```

### Issue: Merge conflicts

**Symptoms**: Git reports conflicts during merge/pull

**Solution**:
```bash
# Update from main
git fetch origin main

# Try merge
git merge origin/main

# If conflicts:
# 1. Open conflicting files
# 2. Look for conflict markers:
#    <<<<<<< HEAD
#    your changes
#    =======
#    their changes
#    >>>>>>> origin/main

# 3. Resolve manually or use tool
git mergetool

# 4. Mark as resolved
git add resolved-file.ipynb

# 5. Complete merge
git commit -m "merge: resolve conflicts with main"
```

### Issue: Notebook outputs too large

**Symptoms**: Git warnings about large files, slow operations

**Solution**:
```bash
# Clear outputs from notebook
uv run jupyter nbconvert --clear-output \
  --inplace path/to/notebook.ipynb

# Re-run with smaller outputs
# - Reduce max_tokens
# - Limit data size
# - Truncate long responses

# Update .gitignore if needed
echo "**/*_large_output.ipynb" >> .gitignore
```

### Getting Help

**Resources**:
- **Documentation**: https://docs.anthropic.com
- **GitHub Issues**: https://github.com/anthropics/anthropic-cookbook/issues
- **GitHub Discussions**: https://github.com/anthropics/anthropic-cookbook/discussions
- **Discord**: https://www.anthropic.com/discord
- **Support**: https://support.anthropic.com

**Before asking for help**:
1. Search existing issues
2. Check CONTRIBUTING.md
3. Review this CLAUDE.md
4. Try troubleshooting steps above

**When reporting issues**:
1. Describe what you're trying to do
2. Show exact commands run
3. Include error messages (full output)
4. Mention your environment (OS, Python version, uv version)
5. List steps to reproduce

---

## Appendix: Quick Reference

### Essential Commands

```bash
# Setup
uv sync --all-extras
uv run pre-commit install
cp .env.example .env

# Development
uv run jupyter notebook
uv run ruff format .
uv run ruff check . --fix
uv run python scripts/validate_notebooks.py

# Testing
uv run jupyter nbconvert --to notebook --execute notebook.ipynb
uv run pre-commit run --all-files
uv run pytest

# Git
git checkout -b username/feature-name
git add .
git commit -m "type(scope): message"
git push -u origin branch-name

# Claude Code
/notebook-review path/to/notebook.ipynb
/model-check
/link-review path/to/file.md
```

### File Locations

```
Key files:
  pyproject.toml                  - Dependencies and configuration
  .pre-commit-config.yaml         - Pre-commit hooks
  .env.example                    - Environment template
  CONTRIBUTING.md                 - Contribution guidelines
  README.md                       - Repository overview

Directories:
  skills/                         - Main educational content
  .github/workflows/              - CI/CD automation
  .claude/commands/               - Claude Code slash commands
  scripts/                        - Validation scripts
```

### Important URLs

- **Anthropic Docs**: https://docs.anthropic.com
- **API Console**: https://console.anthropic.com
- **Model Overview**: https://docs.anthropic.com/en/docs/about-claude/models/overview
- **API Reference**: https://docs.anthropic.com/en/api
- **Cookbook Repo**: https://github.com/anthropics/anthropic-cookbook
- **Issues**: https://github.com/anthropics/anthropic-cookbook/issues
- **Discord**: https://www.anthropic.com/discord

---

**Document Version**: 1.0
**Last Updated**: 2025-11-14
**Repository**: anthropic-cookbook
**Maintainer**: Anthropic

For questions or improvements to this guide, please open an issue or submit a PR.
