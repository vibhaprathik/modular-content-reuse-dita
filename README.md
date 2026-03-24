# Modular Content Reuse using DITA

This repository demonstrates structured content reuse using DITA XML.

## Purpose

The aim of this project is to show how technical documentation can be designed using reusable content components instead of duplicating information across documents.

## Key Concept: Content Reuse

Reusable steps (such as login and logout procedures) are defined once and reused across multiple task topics using DITA conref (content reference).

This approach:
- avoids duplication
- ensures consistency
- simplifies updates and maintenance

## Example Structure

### Reusable Content
Defined in:
- `content/login-steps.dita`
- `content/logout-steps.dita`

### Reused In
- `tasks/user-login.dita`
- `tasks/admin-login.dita`
- `tasks/user-logout.dita`

## How Reuse Works

Instead of rewriting steps, tasks reference existing content:

```xml
<step conref="../content/login-steps.dita#step-enter-username"/>
