# CLAUDE.md - AI Assistant Development Guide

This file provides comprehensive information about the codebase structure, development workflows, and key conventions for AI assistants working on this project.

## Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Development Setup](#development-setup)
- [Development Workflows](#development-workflows)
- [Coding Conventions](#coding-conventions)
- [Testing Guidelines](#testing-guidelines)
- [Git Workflow](#git-workflow)
- [AI Assistant Guidelines](#ai-assistant-guidelines)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)

## Project Overview

**Repository:** dongaagung/claude
**Purpose:** [To be documented as project develops]
**Primary Language:** [To be determined]
**Tech Stack:** [To be determined]

### Key Features
- [Feature 1 - To be documented]
- [Feature 2 - To be documented]

## Repository Structure

```
/
├── .git/               # Git repository metadata
├── CLAUDE.md          # This file - AI assistant guide
├── README.md          # [To be created] User-facing documentation
├── package.json       # [To be created] Node.js project manifest (if applicable)
└── [Other directories to be documented as created]
```

### Directory Descriptions

**To be updated as the project structure develops:**

- `/src/` - Source code
- `/tests/` or `/test/` - Test files
- `/docs/` - Documentation
- `/config/` - Configuration files
- `/scripts/` - Build and utility scripts
- `/public/` or `/dist/` - Built/compiled files

## Development Setup

### Prerequisites

[To be documented based on project requirements]
- Node.js version: [TBD]
- Package manager: [npm/yarn/pnpm - TBD]
- Other dependencies: [TBD]

### Installation

```bash
# Clone the repository
git clone http://127.0.0.1:58410/git/dongaagung/claude
cd claude

# Install dependencies (if Node.js project)
npm install

# Or
yarn install
```

### Environment Configuration

[To be documented]
- Environment variables required
- Configuration file examples
- Secrets management approach

## Development Workflows

### Starting Development

1. **Fetch latest changes:**
   ```bash
   git fetch origin
   git pull origin main
   ```

2. **Create a feature branch:**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make changes and test locally**

4. **Commit and push:**
   ```bash
   git add .
   git commit -m "Descriptive commit message"
   git push -u origin feature/your-feature-name
   ```

### Branch Naming Conventions

- `feature/` - New features
- `fix/` - Bug fixes
- `refactor/` - Code refactoring
- `docs/` - Documentation updates
- `test/` - Test additions or modifications
- `claude/` - AI assistant working branches (temporary)

## Coding Conventions

### General Principles

1. **Code Quality**
   - Write clean, readable, and maintainable code
   - Follow DRY (Don't Repeat Yourself) principle
   - Keep functions small and focused on single responsibility
   - Avoid over-engineering - implement what's needed, not what might be needed

2. **Naming Conventions**
   - Use descriptive and meaningful names
   - [Language-specific conventions to be documented]
   - Constants: UPPER_CASE
   - Variables/Functions: camelCase or snake_case [TBD]
   - Classes: PascalCase
   - Files: [Convention TBD]

3. **Comments and Documentation**
   - Write self-documenting code where possible
   - Add comments only where logic isn't self-evident
   - Use JSDoc/docstrings for public APIs
   - Keep comments up-to-date with code changes

4. **Error Handling**
   - Handle errors at appropriate boundaries
   - Provide meaningful error messages
   - Don't add unnecessary error handling for impossible cases
   - Validate at system boundaries (user input, external APIs)

### Code Style

[To be documented based on project language and tooling]
- Linter: [ESLint/Pylint/etc - TBD]
- Formatter: [Prettier/Black/etc - TBD]
- Configuration files: [TBD]

## Testing Guidelines

### Test Structure

[To be documented]
- Unit tests location and naming
- Integration tests approach
- E2E tests (if applicable)
- Test coverage targets

### Running Tests

```bash
# Run all tests
[Command TBD]

# Run specific test file
[Command TBD]

# Run with coverage
[Command TBD]
```

### Test Writing Principles

- Write tests for critical business logic
- Test edge cases and error conditions
- Keep tests focused and independent
- Use descriptive test names
- Follow AAA pattern: Arrange, Act, Assert

## Git Workflow

### Commit Message Format

Follow conventional commits specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add user authentication with JWT

Implement JWT-based authentication system with login and logout endpoints.
Includes token validation middleware.

Closes #123
```

```
fix(api): handle null response in user service

Add null check before accessing user data to prevent crashes.
```

### Branch Protection

[To be documented based on project requirements]
- Required reviews
- CI/CD checks
- Branch protection rules

## AI Assistant Guidelines

### Core Principles for AI Assistants

1. **Read Before Writing**
   - ALWAYS read existing files before suggesting modifications
   - Understand the current code structure and patterns
   - Don't make assumptions about code you haven't seen

2. **Minimal Changes**
   - Only make changes that are directly requested
   - Avoid refactoring unless explicitly asked
   - Don't add "improvements" beyond the scope
   - Keep solutions simple and focused

3. **Security Awareness**
   - Watch for security vulnerabilities (XSS, SQL injection, etc.)
   - Don't expose sensitive data in code or logs
   - Follow security best practices for the stack
   - Immediately fix any security issues introduced

4. **Context Awareness**
   - Use TodoWrite tool for multi-step tasks
   - Track progress and keep user informed
   - Mark todos as completed immediately after finishing
   - Update documentation as code changes

5. **Testing and Validation**
   - Run tests after making changes
   - Verify builds pass before committing
   - Don't mark tasks complete if tests fail
   - Fix issues before moving to next task

### Tool Usage Guidelines

**Preferred Tools for Common Tasks:**
- **File Search:** Use Glob tool, not `find` or `ls`
- **Content Search:** Use Grep tool, not bash `grep`
- **Read Files:** Use Read tool, not `cat`/`head`/`tail`
- **Edit Files:** Use Edit tool, not `sed`/`awk`
- **Write Files:** Use Write tool, not `echo >`
- **Complex Exploration:** Use Task tool with Explore agent

**Parallel Execution:**
- Run independent operations in parallel
- Use multiple tool calls in single message when possible
- Only run sequentially when operations depend on each other

### Git Operations for AI Assistants

**Critical Rules:**
- Branch names must start with `claude/` and end with session ID
- Always use `git push -u origin <branch-name>`
- Retry network failures up to 4 times with exponential backoff
- Never force push to main/master without explicit permission
- Never skip hooks unless explicitly requested

**Commit Workflow:**
1. Run `git status` and `git diff` in parallel
2. Review all changes before committing
3. Don't commit files with secrets (.env, credentials.json)
4. Write clear, descriptive commit messages
5. Stage relevant files with `git add`
6. Create commit using heredoc for message formatting

**Example:**
```bash
git commit -m "$(cat <<'EOF'
feat(core): add new feature implementation

Detailed description of changes and reasoning.
EOF
)"
```

### Documentation Updates

When making significant changes:
1. Update relevant documentation in sync with code
2. Update this CLAUDE.md if workflow changes
3. Update README.md for user-facing changes
4. Update inline documentation for API changes

### Common Pitfalls to Avoid

❌ **Don't:**
- Create files unnecessarily
- Add features not explicitly requested
- Use bash commands for file operations
- Guess at URLs or file paths
- Skip reading files before editing
- Make backwards-compatibility hacks
- Add excessive error handling
- Create premature abstractions

✅ **Do:**
- Read existing code first
- Make minimal, focused changes
- Use specialized tools appropriately
- Ask for clarification when needed
- Test changes before committing
- Keep solutions simple
- Follow existing patterns
- Update documentation

## Common Tasks

### Adding a New Feature

1. Read relevant existing code
2. Create TodoWrite list if complex (3+ steps)
3. Implement feature following existing patterns
4. Write/update tests
5. Run test suite
6. Update documentation
7. Commit with clear message
8. Push to feature branch

### Fixing a Bug

1. Reproduce the bug if possible
2. Identify root cause by reading code
3. Implement minimal fix
4. Add test to prevent regression
5. Verify fix resolves issue
6. Commit and push

### Refactoring Code

1. Only refactor when explicitly requested
2. Ensure tests exist before refactoring
3. Make changes incrementally
4. Run tests after each change
5. Keep commits focused on specific refactorings

### Running Build/Tests

```bash
# Build project
[Command TBD]

# Run tests
[Command TBD]

# Lint code
[Command TBD]

# Format code
[Command TBD]
```

## Troubleshooting

### Common Issues

**Build Failures:**
- [To be documented based on common issues]

**Test Failures:**
- [To be documented based on common issues]

**Git Issues:**
- If push fails with 403, verify branch starts with `claude/` and has session ID
- For network errors, retry with exponential backoff

**Environment Issues:**
- [To be documented based on common issues]

### Getting Help

- Check existing documentation
- Review similar code in the project
- Consult this CLAUDE.md for guidelines
- Ask user for clarification when requirements are unclear

## Maintenance Notes

### Last Updated
- **Date:** 2025-12-30
- **Updated By:** Claude (AI Assistant)
- **Changes:** Initial creation of CLAUDE.md template

### Future Documentation Needs

As the project evolves, update this document with:
- [ ] Actual project tech stack and dependencies
- [ ] Specific file structure and organization
- [ ] Build and deployment processes
- [ ] API documentation and endpoints
- [ ] Database schema (if applicable)
- [ ] Environment variables and configuration
- [ ] CI/CD pipeline details
- [ ] Performance considerations
- [ ] Security guidelines specific to stack
- [ ] Third-party integrations
- [ ] Monitoring and logging approach

---

**Note to Future Maintainers:** Keep this document updated as the project evolves. This file is crucial for AI assistants to work effectively on the codebase. When making significant architectural changes, update the relevant sections immediately.
