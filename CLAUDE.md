# CLAUDE.md - AI Assistant Development Guide

> **Last Updated:** 2025-12-23
> **Repository Status:** Initial setup - empty repository

This document provides comprehensive guidance for AI assistants (like Claude) working on this codebase. It outlines the repository structure, development workflows, coding conventions, and best practices.

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Coding Conventions](#coding-conventions)
5. [Git Practices](#git-practices)
6. [Testing Guidelines](#testing-guidelines)
7. [Documentation Standards](#documentation-standards)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)
10. [AI Assistant Guidelines](#ai-assistant-guidelines)

---

## 🎯 Repository Overview

### Current State
- **Status:** Empty repository (initial setup)
- **Purpose:** To be determined based on first commits
- **Tech Stack:** To be established

### Quick Start for New Contributors
```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd -

# Install dependencies (once project type is established)
# npm install / pip install -r requirements.txt / etc.
```

---

## 📁 Codebase Structure

### Expected Directory Layout
*(To be updated as the project structure emerges)*

```
/
├── src/                 # Source code files
├── tests/               # Test files
├── docs/                # Documentation
├── config/              # Configuration files
├── scripts/             # Utility scripts
├── .github/             # GitHub workflows and templates
├── CLAUDE.md            # This file - AI assistant guide
├── README.md            # Project overview and setup instructions
├── .gitignore           # Git ignore patterns
└── [build files]        # Package.json, requirements.txt, etc.
```

### Key Directories
*(Update this section as directories are created)*

- **`src/`** - Main application source code
- **`tests/`** - Unit tests, integration tests, and test utilities
- **`docs/`** - Project documentation and guides
- **`config/`** - Environment configs and settings

---

## 🔄 Development Workflow

### Branch Strategy

1. **Main Branch Protection**
   - Never commit directly to `main` or `master`
   - All changes go through feature branches and pull requests

2. **Feature Branch Naming**
   - Format: `claude/<description>-<session-id>`
   - Example: `claude/add-authentication-x7k2L`
   - Session ID suffix is required for automated workflows

3. **Branch Lifecycle**
   ```bash
   # Create feature branch
   git checkout -b claude/feature-name-abc123

   # Make changes and commit
   git add .
   git commit -m "Add feature description"

   # Push to remote (use -u for first push)
   git push -u origin claude/feature-name-abc123

   # Create pull request after pushing
   ```

### Commit Message Guidelines

Follow the conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semi-colons, etc.)
- `refactor`: Code refactoring without changing functionality
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(auth): add user authentication system

Implement JWT-based authentication with login and signup endpoints.
Includes middleware for route protection.

Closes #123
```

```
fix(api): resolve null pointer exception in user service

Handle edge case where user profile might not exist.
```

---

## 📝 Coding Conventions

### General Principles

1. **Readability First**
   - Write clear, self-documenting code
   - Use descriptive variable and function names
   - Avoid clever tricks that sacrifice clarity

2. **DRY (Don't Repeat Yourself)**
   - Extract repeated logic into functions
   - Create utilities for common operations
   - Avoid premature abstraction (wait for 3+ uses)

3. **KISS (Keep It Simple, Stupid)**
   - Prefer simple solutions over complex ones
   - Don't over-engineer
   - Only add features that are needed now

4. **Error Handling**
   - Handle errors at system boundaries (user input, external APIs)
   - Let internal errors bubble up unless recovery is possible
   - Provide meaningful error messages

### Code Style
*(To be updated based on project language and tooling)*

- **Indentation:** Use consistent spacing (2 or 4 spaces, or tabs)
- **Line Length:** Aim for 80-100 characters max
- **Naming:**
  - Variables: `camelCase` or `snake_case`
  - Functions: `camelCase` or `snake_case`
  - Classes: `PascalCase`
  - Constants: `UPPER_SNAKE_CASE`

### Comments and Documentation

- **When to Comment:**
  - Non-obvious business logic
  - Complex algorithms
  - Workarounds for bugs/limitations
  - API contracts

- **When NOT to Comment:**
  - Obvious code (let the code speak)
  - Redundant descriptions
  - Commented-out code (use git history instead)

**Good:**
```javascript
// Calculate compound interest using A = P(1 + r/n)^(nt)
const interest = principal * Math.pow(1 + rate / periods, periods * time);
```

**Bad:**
```javascript
// Add 1 to counter
counter = counter + 1;
```

---

## 🔧 Git Practices

### Before Committing

1. **Review Changes**
   ```bash
   git status
   git diff
   ```

2. **Stage Relevant Files**
   ```bash
   git add <specific-files>
   # Avoid: git add . (unless intentional)
   ```

3. **Run Tests**
   - Ensure all tests pass
   - Add tests for new features
   - Update tests for changes

4. **Check for Secrets**
   - Never commit API keys, passwords, or credentials
   - Use environment variables
   - Check `.env` files are in `.gitignore`

### Push Strategy

- Use exponential backoff for network failures
- Retry up to 4 times: 2s, 4s, 8s, 16s delays
- Always use `-u` flag on first push to set upstream

```bash
# First push
git push -u origin claude/feature-name-abc123

# Subsequent pushes
git push
```

### Pull Request Checklist

- [ ] Branch is up to date with base branch
- [ ] All tests pass
- [ ] Code follows project conventions
- [ ] Documentation is updated
- [ ] Commit messages are clear
- [ ] No merge conflicts
- [ ] PR description explains changes

---

## 🧪 Testing Guidelines

### Test Organization

```
tests/
├── unit/           # Unit tests for individual functions/classes
├── integration/    # Integration tests for modules working together
├── e2e/            # End-to-end tests for full workflows
└── fixtures/       # Test data and mocks
```

### Testing Principles

1. **Test Coverage**
   - Aim for 80%+ coverage on critical paths
   - 100% coverage on business logic
   - Focus on behavior, not implementation

2. **Test Structure (AAA Pattern)**
   ```javascript
   test('should calculate total price correctly', () => {
     // Arrange
     const items = [{ price: 10 }, { price: 20 }];

     // Act
     const total = calculateTotal(items);

     // Assert
     expect(total).toBe(30);
   });
   ```

3. **Test Independence**
   - Tests should not depend on each other
   - Each test should clean up after itself
   - Use fresh data/mocks for each test

### Running Tests
*(Update commands based on project setup)*

```bash
# Run all tests
npm test / pytest / go test ./...

# Run specific test file
npm test -- path/to/test.js

# Run with coverage
npm test -- --coverage

# Watch mode for development
npm test -- --watch
```

---

## 📚 Documentation Standards

### README.md Requirements

Every project should have:
- Project description and purpose
- Prerequisites and dependencies
- Installation instructions
- Usage examples
- Configuration guide
- Contributing guidelines
- License information

### Code Documentation

1. **Public APIs**
   - Document all public functions/methods
   - Include parameter types and return values
   - Provide usage examples

2. **Complex Logic**
   - Explain the "why" not the "what"
   - Link to relevant documentation/resources
   - Note any assumptions or limitations

3. **Configuration**
   - Document all environment variables
   - Provide example config files
   - Explain security implications

### CLAUDE.md Maintenance

- Update this file when:
  - Project structure changes significantly
  - New conventions are adopted
  - Development workflow evolves
  - New tools or dependencies are added

---

## 🛠️ Common Tasks

### Adding a New Feature

1. Create feature branch from main
2. Implement feature with tests
3. Update documentation
4. Commit with descriptive message
5. Push branch and create PR
6. Address review feedback
7. Merge after approval

### Fixing a Bug

1. Reproduce the bug with a test
2. Create fix branch
3. Implement fix
4. Verify test now passes
5. Commit and push
6. Create PR with issue reference

### Refactoring Code

1. Ensure test coverage exists
2. Make incremental changes
3. Run tests after each change
4. Commit frequently
5. Document any API changes

### Updating Dependencies

1. Review changelog for breaking changes
2. Update one dependency at a time
3. Run full test suite
4. Update code if needed
5. Document migration steps

---

## 🔍 Troubleshooting

### Common Issues

#### Git Push Fails with 403
- **Cause:** Branch name doesn't match required format
- **Solution:** Ensure branch starts with `claude/` and ends with session ID
- **Example:** `claude/add-feature-x7k2L`

#### Tests Failing Locally
- **Cause:** Missing dependencies or environment variables
- **Solution:** Run installation commands, check `.env.example`

#### Merge Conflicts
- **Solution:**
  ```bash
  git fetch origin main
  git rebase origin/main
  # Resolve conflicts
  git rebase --continue
  ```

### Getting Help

1. Check project documentation
2. Search existing issues on GitHub
3. Review commit history for similar changes
4. Ask in team communication channels

---

## 🤖 AI Assistant Guidelines

### Core Principles for AI Assistants

1. **Read Before Modifying**
   - Always read files before making changes
   - Understand existing patterns and conventions
   - Follow established code style

2. **Minimal Changes**
   - Only change what's necessary
   - Don't refactor unrelated code
   - Avoid adding extra features

3. **Test-Driven Development**
   - Write tests for new features
   - Ensure tests pass before committing
   - Update tests when modifying code

4. **Clear Communication**
   - Explain what changes are being made
   - Reference specific files and line numbers
   - Use format: `file_path:line_number`

### Task Planning with TodoWrite

For complex tasks, use TodoWrite to:
- Break down work into steps
- Track progress
- Ensure nothing is forgotten
- Provide visibility to users

Example workflow:
```
1. Research existing implementation
2. Design approach
3. Implement core functionality
4. Add tests
5. Update documentation
6. Commit and push
```

### Security Awareness

- Never commit secrets or credentials
- Validate input at system boundaries
- Avoid common vulnerabilities:
  - SQL injection
  - XSS (Cross-Site Scripting)
  - Command injection
  - Path traversal
  - CSRF (Cross-Site Request Forgery)

### Code Review Checklist

Before finalizing changes:
- [ ] Code follows project conventions
- [ ] Tests are added/updated
- [ ] Documentation is updated
- [ ] No security vulnerabilities introduced
- [ ] No backwards-compatibility breaks (unless intentional)
- [ ] Error handling is appropriate
- [ ] Performance impact is considered
- [ ] Dependencies are justified

### Handling Ambiguity

When requirements are unclear:
1. Explore the codebase first
2. Identify multiple possible approaches
3. Present options with trade-offs
4. Ask clarifying questions
5. Document assumptions made

### Tool Usage Best Practices

1. **Parallel Tool Calls**
   - Use parallel calls for independent operations
   - Examples: Reading multiple files, running independent searches

2. **Sequential Tool Calls**
   - Use sequential calls when operations depend on each other
   - Examples: Read file → Edit file → Commit changes

3. **Specialized Tools**
   - Prefer `Read` over `cat`
   - Prefer `Edit` over `sed`
   - Prefer `Grep` over command-line `grep`
   - Use `Task` tool for complex exploration

### File Operations

**Reading Files:**
```
✓ Use Read tool
✗ Avoid: cat, head, tail via Bash
```

**Editing Files:**
```
✓ Use Edit tool with exact string matching
✓ Preserve original indentation
✗ Avoid: sed, awk via Bash
```

**Creating Files:**
```
✓ Use Write tool
✓ Only create when necessary
✗ Avoid: echo > or cat << EOF via Bash
✗ Don't create unnecessary documentation
```

### Git Operations via AI

**Committing:**
```bash
# Good: Clear message via heredoc
git commit -m "$(cat <<'EOF'
feat(api): add user authentication

Implement JWT-based auth with login/signup endpoints.
Includes middleware for route protection.
EOF
)"
```

**Creating Pull Requests:**
```bash
# Use gh CLI with heredoc for body
gh pr create --title "Add authentication" --body "$(cat <<'EOF'
## Summary
- Implemented JWT authentication
- Added login/signup endpoints
- Created auth middleware

## Test plan
- [ ] Test login with valid credentials
- [ ] Test signup with new user
- [ ] Verify protected routes require auth
EOF
)"
```

---

## 📊 Project Evolution

### Tracking Changes

As the project grows, maintain this section to track:
- Major architectural decisions
- Technology choices and rationale
- Deprecated patterns and migrations
- Performance optimizations
- Security improvements

### Version History of This Document

- **2025-12-23:** Initial CLAUDE.md created for empty repository
- *(Add entries as significant updates occur)*

---

## 🎓 Learning Resources

### Recommended Reading
- Project-specific documentation (add links as created)
- Technology stack documentation
- Best practices guides for chosen languages/frameworks

### External Resources
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Best Practices](https://git-scm.com/book/en/v2)
- [Test-Driven Development](https://martinfowler.com/bliki/TestDrivenDevelopment.html)

---

## 📧 Contact and Support

### Maintainers
*(To be added as project grows)*

### Contributing
For contribution guidelines, see CONTRIBUTING.md (to be created)

---

**Note for AI Assistants:** This document should be kept up-to-date as the project evolves. When making significant changes to the codebase structure, workflows, or conventions, update the relevant sections in this file. Treat this as a living document that grows with the project.
