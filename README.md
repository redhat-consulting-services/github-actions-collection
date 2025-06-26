# github-actions-collection

A collection of re-usable github actions.

## Calling a reusable action

```yaml
name: Ansible Code Validation

on:
  push:
    branches:
      - main
    paths:
      - '**/*.yml'
      - '**/*.yaml'
      - '**.ansible-lint'
  pull_request:
    branches:
      - main
    paths:
      - '**/*.yml'
      - '**/*.yaml'
      - '**.ansible-lint'

jobs:
  ansible-validation:
    uses: redhat-consulting-services/github-actions-collection/.github/workflows/ansible-validation.yml@main
```
