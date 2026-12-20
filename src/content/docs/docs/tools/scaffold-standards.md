---
title: playbook_scaffold_standards
description: The one tool that writes. Creates a standards project from the base pack plus the language packs you pick.
sidebar:
  order: 9
---

For a Python project called billing, begin with a preview.

```text
playbook_list_templates(language="python")
playbook_scaffold_standards(project="billing", languages=["python"],
    placeholders={"python_package":"billing"}, dry_run=true)
```

Show the proposed documents, commands, versions and values to the project
owner. Only after approval, repeat the same inputs with the returned
`structuredContent.preview_id` and an explicit write flag.

```text
playbook_scaffold_standards(project="billing", languages=["python"],
    placeholders={"python_package":"billing"}, dry_run=false,
    preview_id="<approved preview ID>")
playbook_get_guardrails(project="billing")
playbook_get_workflow(project="billing", intent="add pagination to /orders")
```

Omitting `dry_run` previews. A changed manifest needs a new preview and
approval. The digest detects changes. Human consent is the client's
responsibility. Creation is additive and refuses existing projects. After a
lost response, check for the project before retrying.

Documents, including AGENTS.md and scripts, are stored in SQLite. No files
are installed in the target checkout. Use repository-native commands, review
examples before use, and record missing prerequisites. Document health
describes the standards corpus. It does not measure code quality or test results.


On shared servers creation requires an enabled writer and admin permission. In OAuth mode request `playbook:scaffold`. Check `isError` and repeat the preview if inputs change.
