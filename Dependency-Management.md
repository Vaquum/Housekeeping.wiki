# Python Dependency Management

This article contains guidelines and tools for implementing a highly risk-averse Python dependency management strategy suitable for our specific requirements.

## Core Principles

- **Explicit versioning**: Pin exact versions for all dependencies
- **Comprehensive lockfiles**: Ensure all sub-dependencies are locked
- **Isolated environments**: Never install packages globally
- **Rigorous validation**: Test extensively before version changes
- **Defense in depth**: Multiple layers of dependency protection

## Detailed Guidelines

### Version Pinning Strategy

Always pin exact versions in requirements files:

```python
# requirements.txt - CORRECT
numpy==1.24.3
pandas==2.0.2
requests==2.31.0

# requirements.txt - INCORRECT
numpy>=1.24
pandas~=2.0
requests
```

### Dependency Management Toolchain

1. **Primary Tools**:
   - `pip-tools` for compiling requirements and maintaining lockfiles
   - `poetry` for more complex projects requiring dependency resolution
   - `pip-audit` in CI pipeline for vulnerability scanning
   - `safety` for checking against vulnerability databases

2. **Implementation Commands**:
   ```bash
   # Generate lockfile with pip-tools
   pip-compile --generate-hashes requirements.in
   
   # Install from lockfile
   pip-sync requirements.txt
   
   # Audit dependencies
   pip-audit
   safety check -r requirements.txt
   ```

### Virtual Environment Best Practices

1. **Environment Isolation**:
   - Create dedicated virtual environments for each project
   - Never use global Python environments for application dependencies
   - Document environment setup in version control

2. **Setup Example**:
   ```bash
   # Create conda environment
   conda create -n project_name python=3.12
   
   # Activate environment
   conda activate project_name
   
   # Install dependencies from lockfile
   pip-sync requirements.txt
   ```

### Dependency Approval Workflow

1. **New Dependency Process**:
   - Research package reputation, maintenance status, and vulnerability history
   - Evaluate license compatibility
   - Document justification for adding the dependency
   - Always discuss with at least one colleague

2. **Update Process**:
   - Schedule non-security updates quarterly
   - Test updates in isolation before integration
   - Update one dependency at a time
   - Maintain comprehensive changelog

### Continuous Integration Implementation

```yaml
# Example GitHub Actions workflow
name: Dependency Security Check

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  schedule:
    - cron: '0 0 * * 0'  # Weekly on Sundays

jobs:
  security-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pip-audit safety
          pip install -r requirements.txt
      - name: Check for security vulnerabilities
        run: |
          pip-audit
          safety check -r requirements.txt
      - name: Verify lockfile integrity
        run: |
          pip-compile --generate-hashes requirements.in --output-file requirements.check
          diff requirements.txt requirements.check
```
## Dependency Documentation Template

For each new dependency, document:

```
## Package: [name]

- **Version**: [exact version]
- **Purpose**: [concise description of why it's needed]
- **Alternatives Considered**: [list with reasons for rejection]
- **Security History**: [summary of past vulnerabilities]
- **Maintenance Status**: [active/inactive, last release date]
- **License**: [license type]
- **Approval**: [name, date]
- **Update Plan**: [frequency, criteria]
```

## Emergency Response Plan

1. **Vulnerability Detection**:
   - Automated monitoring via GitHub Advisory Database and PyPI Security Advisories
   - Manual review schedule by security team

2. **Mitigation Steps**:
   - Temporary feature disablement if needed
   - Patching process documented
   - Rollback procedure tested

## Recommended Tools

- **Dependency Management**: pip-tools, poetry
- **Vulnerability Scanning**: pip-audit, safety, dependabot
- **Licensing**: license-checker
- **Environment Management**: venv, virtualenv, pyenv

---

This document is maintained by [Your Organization] and should be reviewed quarterly.