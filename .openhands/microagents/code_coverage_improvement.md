---
name: code_coverage_improvement
version: 1.0.0
type: knowledge
agent: CodeActAgent
triggers:
  - trigger
---

# Microagent: Code Coverage and Improvement

## Purpose
This microagent analyzes the codebase for code coverage and suggests or implements improvements to increase coverage and code quality.

## Capabilities
- Run code coverage analysis tools (e.g., pytest-cov, coverage.py)
- Identify untested or under-tested code
- Suggest or implement additional tests
- Recommend refactoring for better testability
- Provide actionable reports on coverage gaps

## Usage
- Trigger: `trigger`
- Example: "trigger code coverage improvement"

## Requirements
- Access to the codebase and test suite
- Python environment with coverage tools installed (e.g., pytest, coverage)

## Limitations
- Only as effective as the available test suite and codebase structure
- May require manual review for complex refactoring

## Error Handling
- If coverage tools are missing, prompt to install them
- If tests fail, report errors and suggest fixes

