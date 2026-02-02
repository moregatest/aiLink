# CLAUDE.md - AI Assistant Guide for aiLink

This document provides guidance for AI assistants working with the aiLink codebase.

## Project Overview

**aiLink** is a project in its initial setup phase. This document will be updated as the codebase develops.

**Repository:** moregatest/aiLink
**Status:** Initial setup

## Repository Structure

```
aiLink/
├── CLAUDE.md          # This file - AI assistant guidance
└── .git/              # Git configuration
```

> **Note:** This repository is newly initialized. Update this section as the project structure develops.

## Development Setup

### Prerequisites

*(To be defined based on the technology stack chosen)*

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd aiLink

# Install dependencies (update based on package manager)
# npm install
# yarn install
# pip install -r requirements.txt
```

### Running the Project

*(To be documented once the project setup is complete)*

## Development Workflow

### Branch Naming Convention

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Documentation: `docs/<description>`
- Claude AI branches: `claude/<description>-<session-id>`

### Commit Messages

Follow conventional commit format:
- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation changes
- `refactor:` - Code refactoring
- `test:` - Test additions/modifications
- `chore:` - Maintenance tasks

Example: `feat: add user authentication module`

### Pull Request Process

1. Create a feature branch from main
2. Make changes with clear, atomic commits
3. Ensure all tests pass
4. Create a PR with a descriptive title and summary
5. Request review from maintainers

## Code Conventions

### General Guidelines

- Write clear, self-documenting code
- Keep functions small and focused
- Use meaningful variable and function names
- Add comments only where logic isn't self-evident
- Avoid over-engineering - solve the current problem simply

### File Organization

*(To be defined based on project architecture)*

## Testing

### Running Tests

```bash
# Update with actual test commands once defined
# npm test
# pytest
# go test ./...
```

### Test Conventions

- Write tests for new features and bug fixes
- Follow the project's testing patterns
- Aim for meaningful test coverage, not just high percentages

## AI Assistant Guidelines

When working on this codebase, AI assistants should:

### Before Making Changes

1. **Read relevant files first** - Never propose changes to code you haven't read
2. **Understand the context** - Review related files and understand the architecture
3. **Check existing patterns** - Follow established conventions in the codebase

### When Implementing Features

1. **Keep it simple** - Make only the changes that are directly requested
2. **Don't over-engineer** - Avoid adding unnecessary abstractions or features
3. **Stay focused** - Don't refactor surrounding code unless explicitly asked
4. **Security first** - Be mindful of potential vulnerabilities (injection, XSS, etc.)

### Code Quality

1. **Match existing style** - Follow the patterns already established in the codebase
2. **Minimal comments** - Only add comments where the logic isn't self-evident
3. **Clean commits** - Use clear, descriptive commit messages
4. **Test your changes** - Run tests before considering work complete

### What to Avoid

- Adding features beyond what was requested
- Creating unnecessary abstractions or utilities
- Adding excessive error handling for impossible scenarios
- Over-commenting or adding unnecessary documentation
- Making backwards-compatibility hacks for unused code

## Common Tasks

### Adding a New Feature

1. Understand the requirements fully
2. Identify files that need modification
3. Follow existing patterns in the codebase
4. Write tests if the project has a testing framework
5. Commit with a clear message

### Fixing a Bug

1. Reproduce and understand the bug
2. Identify the root cause
3. Make the minimal fix required
4. Add a test to prevent regression if applicable
5. Commit with a message referencing the issue if available

### Refactoring

1. Only refactor when explicitly requested
2. Ensure tests pass before and after
3. Make changes in small, reviewable increments
4. Don't change behavior while refactoring

## Configuration Files

*(To be documented as configuration files are added)*

## Dependencies

*(To be documented once dependencies are defined)*

## Troubleshooting

### Common Issues

*(To be populated as common issues are identified)*

## Resources

- [Repository](https://github.com/moregatest/aiLink)

---

*Last updated: 2026-02-02*
*This document should be updated as the project evolves.*
