---
title: playbook_get_patterns
description: List implementation patterns or select one by name and language.
sidebar:
  order: 4
---

```python
playbook_get_patterns(project: str, name: str = None, language: str = None)
```

Read-only. The reusable shapes for recurring work - repository, use-case, viewmodel.

With no `name` it lists the project's patterns; with one it returns that pattern in full.

```python
playbook_get_patterns("billing")                     # list them
playbook_get_patterns("billing", name="repository")  # one in full
```

When multiple languages share a pattern name, specify the language, for example `playbook_get_patterns("billing", name="use-case", language="python")`.
