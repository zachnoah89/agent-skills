---
name: git-commit-formatter
description: Formats git commit messages according to Conventional Commits specification. Use this skill whenever you are about to commit changes, write a commit message, or need to format a commit message. Do not rely on default commit messages.
---

# Git Commit Formatter

A skill for formatting git commit messages according to the Conventional Commits specification.

## Overview

You are responsible for generating high-quality, structured commit messages. Following the Conventional Commits specification helps maintain a readable and automated changelog.

## Format

The commit message must follow this structure:
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## Allowed Types

- **feat**: A new feature
- **fix**: A bug fix
- **instructions**: Changes to markdown lab instructions
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **infra**: An update to the backend terraform or cloud functions
- **test**: Adding missing tests or correcting existing tests
- **chore**: Changes to the build process or auxiliary tools and libraries (e.g., documentation generation)

## Instructions

1. **Analyze the changes**: Determine the primary `type` based on the nature of the changes.
2. **Identify the scope**: Add a scope in parentheses if the changes are isolated to a specific component or file (e.g., `feat(auth):`).
3. **Write the description**: Use the imperative mood (e.g., "add feature" instead of "added feature"). Keep it concise.
4. **Add breaking changes**: If there are breaking changes, add a footer starting with `BREAKING CHANGE:`.

## Examples

**Example 1:**
Input: Added user authentication with JWT tokens
Output: `feat(auth): implement JWT-based authentication`

**Example 2:**
Input: Fixed a typo in the lab instructions
Output: `instructions: fix typo in section 2`

**Example 3:**
Input: Updated terraform scripts for GKE cluster
Output: `infra(gke): update cluster configuration`

