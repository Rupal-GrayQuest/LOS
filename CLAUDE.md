# CLAUDE.md - AI Assistant Guide for LOS Repository

**Last Updated**: 2025-12-03
**Repository**: LOS
**Purpose**: This document provides context and guidelines for AI assistants working on this codebase.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflow](#development-workflow)
4. [Code Conventions](#code-conventions)
5. [Key Dependencies](#key-dependencies)
6. [Testing Guidelines](#testing-guidelines)
7. [Deployment Process](#deployment-process)
8. [Common Tasks](#common-tasks)
9. [AI Assistant Guidelines](#ai-assistant-guidelines)
10. [Troubleshooting](#troubleshooting)

---

## Project Overview

### About LOS

**Current Status**: 🚀 New Repository - In Initial Development Phase

This repository is in its early stages. As the project develops, this section should be updated with:

- **Purpose**: What problem does LOS solve?
- **Target Users**: Who will use this system?
- **Core Features**: What are the main capabilities?
- **Technology Stack**: What languages/frameworks are used?
- **Architecture**: High-level system design overview

### Project Goals

*To be defined as the project evolves*

---

## Repository Structure

### Current Structure

```
LOS/
├── .git/              # Git version control
├── README.md          # Project readme (currently minimal)
└── CLAUDE.md          # This file - AI assistant guide
```

### Planned Structure

As the project grows, document the directory structure here:

```
LOS/
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
├── config/            # Configuration files
├── scripts/           # Build and deployment scripts
└── .github/           # GitHub workflows and templates
```

**Note to AI Assistants**: Update this section as new directories and files are added.

---

## Development Workflow

### Git Branch Strategy

**Current Branch**: `claude/claude-md-miqcg5um4m8fiev4-01Q4SUHFown2dRVrbKmXPPrU`

#### Branch Naming Convention

- **Feature branches**: `feature/<descriptive-name>`
- **Bug fix branches**: `fix/<issue-description>`
- **Claude AI branches**: `claude/claude-<session-id>`
- **Hotfix branches**: `hotfix/<critical-fix>`

#### Git Workflow

1. **Always work on designated feature branches** - Never commit directly to main
2. **Commit frequently** with descriptive messages
3. **Push regularly** to back up work and enable collaboration
4. **Create pull requests** for code review before merging to main

### Commit Message Format

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style/formatting changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples**:
```
feat(auth): add user authentication module

Implements JWT-based authentication with refresh tokens.
Includes login, logout, and token refresh endpoints.

Closes #123
```

```
fix(api): resolve null pointer exception in data parser

Added null checks before accessing nested properties.
```

### Pull Request Guidelines

When creating pull requests:

1. **Title**: Clear, descriptive summary of changes
2. **Description**: Explain what changed and why
3. **Testing**: Describe how changes were tested
4. **Breaking Changes**: Highlight any breaking changes
5. **Related Issues**: Link to relevant issues

---

## Code Conventions

### General Principles

1. **Simplicity**: Write simple, readable code over clever optimizations
2. **Consistency**: Follow established patterns in the codebase
3. **Documentation**: Comment complex logic, not obvious code
4. **DRY**: Don't Repeat Yourself - extract common patterns
5. **YAGNI**: You Aren't Gonna Need It - avoid premature abstraction

### Code Style

*To be defined based on chosen programming language(s)*

When a primary language is chosen, document:
- Naming conventions (variables, functions, classes)
- File organization patterns
- Import/module structure
- Error handling patterns
- Logging conventions

### Security Best Practices

- **Input Validation**: Always validate and sanitize user input
- **Authentication**: Use established libraries, never roll your own crypto
- **Secrets Management**: Never commit secrets, use environment variables
- **SQL Injection**: Use parameterized queries or ORMs
- **XSS Prevention**: Escape output, use CSP headers
- **OWASP Top 10**: Be aware of common vulnerabilities

---

## Key Dependencies

*To be documented when dependencies are added*

### Production Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| TBD | - | - |

### Development Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| TBD | - | - |

### Updating Dependencies

*Document dependency update process when established*

---

## Testing Guidelines

### Test Strategy

*To be defined as testing approach is established*

Recommended testing layers:
1. **Unit Tests**: Test individual functions/classes
2. **Integration Tests**: Test component interactions
3. **End-to-End Tests**: Test complete user workflows
4. **Performance Tests**: Test system under load

### Running Tests

```bash
# Commands to be added when test framework is chosen
# Example: npm test, pytest, go test, etc.
```

### Test Coverage Goals

- Aim for >80% code coverage
- 100% coverage for critical business logic
- All bug fixes should include regression tests

---

## Deployment Process

*To be documented when deployment strategy is established*

### Environments

- **Development**: Local development environment
- **Staging**: Pre-production testing environment
- **Production**: Live production environment

### Deployment Steps

*Document CI/CD pipeline when configured*

---

## Common Tasks

### Setting Up Development Environment

```bash
# Clone the repository
git clone <repository-url>
cd LOS

# Additional setup steps to be added as project develops
```

### Adding a New Feature

1. Create a feature branch: `git checkout -b feature/your-feature`
2. Implement the feature following code conventions
3. Add tests for new functionality
4. Update documentation if needed
5. Commit with descriptive messages
6. Push and create a pull request

### Fixing a Bug

1. Create a bug fix branch: `git checkout -b fix/bug-description`
2. Write a failing test that reproduces the bug
3. Fix the bug
4. Verify the test passes
5. Commit and create a pull request

### Updating Documentation

- Update relevant .md files when making changes
- Keep CLAUDE.md in sync with codebase evolution
- Document architectural decisions in docs/architecture/
- Update API documentation for public interfaces

---

## AI Assistant Guidelines

### Working with This Repository

#### Before Making Changes

1. **Read Existing Code**: Always read files before modifying them
2. **Understand Context**: Check related files and dependencies
3. **Follow Patterns**: Maintain consistency with existing code style
4. **Check Tests**: Run tests before and after changes

#### During Development

1. **Use TodoWrite**: Track multi-step tasks with the todo list
2. **Commit Frequently**: Make small, focused commits
3. **Test Incrementally**: Verify changes work as you go
4. **Ask Questions**: Clarify requirements when ambiguous

#### Best Practices

- **Avoid Over-Engineering**: Don't add unnecessary complexity
- **No Premature Optimization**: Focus on clarity first
- **Minimal Changes**: Only change what's necessary
- **Security First**: Always consider security implications
- **No Placeholders**: Never use placeholder values in production code

#### What NOT to Do

- ❌ Don't commit secrets or sensitive data
- ❌ Don't push directly to main branch
- ❌ Don't skip tests
- ❌ Don't ignore linter warnings without reason
- ❌ Don't add dependencies without justification
- ❌ Don't create files unless absolutely necessary
- ❌ Don't add comments, docstrings, or type hints to code you didn't change

### Communication Style

- Be concise and direct
- Focus on technical accuracy
- Provide objective feedback
- Explain reasoning for decisions
- Ask clarifying questions when needed

### Tool Usage

When working on this repository:

- Use **Read** to examine files before editing
- Use **Edit** for targeted changes to existing files
- Use **Write** only for new files (prefer editing existing ones)
- Use **Grep** and **Glob** for code exploration
- Use **Task** tool for complex, multi-step operations
- Use **TodoWrite** to track progress on complex tasks

### Git Operations

**For Commits:**
```bash
# Stage changes
git add <files>

# Commit with descriptive message
git commit -m "type(scope): description"
```

**For Pushing:**
```bash
# Always use -u flag for new branches
git push -u origin <branch-name>

# Branch name must start with 'claude/' and end with session ID
# Example: claude/claude-md-miqcg5um4m8fiev4-01Q4SUHFown2dRVrbKmXPPrU
```

**Retry Logic:**
- If push fails due to network: retry up to 4 times
- Use exponential backoff: 2s, 4s, 8s, 16s

---

## Troubleshooting

### Common Issues

*To be populated as common issues are identified*

#### Build Failures

*Document common build issues and solutions*

#### Test Failures

*Document common test issues and solutions*

#### Dependency Issues

*Document dependency resolution strategies*

### Getting Help

- Check existing documentation in `/docs`
- Review closed issues for similar problems
- Check commit history for context on changes
- Ask maintainers for clarification

---

## Maintenance

### Keeping This Document Updated

**Important**: This CLAUDE.md file should be kept up-to-date as the project evolves.

Update this file when:
- ✅ New directories or major files are added
- ✅ Development workflows change
- ✅ New dependencies are added
- ✅ Testing strategy is established
- ✅ Deployment process is defined
- ✅ Common issues are identified
- ✅ Code conventions are established
- ✅ Architecture decisions are made

### Version History

| Date | Changes | Updated By |
|------|---------|------------|
| 2025-12-03 | Initial CLAUDE.md creation | AI Assistant |

---

## Additional Resources

### External Documentation

*Links to relevant external resources*

- Project Management: TBD
- Design Documents: TBD
- API Documentation: TBD
- Wiki/Knowledge Base: TBD

### Team Contacts

*To be populated when team structure is established*

---

**Note**: This is a living document. Please keep it updated as the project grows and evolves. Future AI assistants will rely on the accuracy and completeness of this information.
