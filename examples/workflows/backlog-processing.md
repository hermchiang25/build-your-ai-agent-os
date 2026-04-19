# Backlog Processing

Turn messy captured notes into organized, goal-aligned tasks.

## Trigger

```
Process my backlog
```

## Steps

### 1. Read Context

- Read BACKLOG.md for raw items.
- Read GOALS.md for current priorities and goal alignment.

### 2. Scan for Duplicates

Check Tasks/ for existing tasks that match backlog items. Flag duplicates instead of creating new ones.

### 3. Classify Each Item

For each backlog item, determine:
- Is it actionable? (If not, move to Knowledge/ or discard)
- What goal does it support?
- What priority level? (P0-P3)
- What category? (technical, writing, research, admin, personal, other)

### 4. Create Task Files

For each actionable item, create a task file in Tasks/ using the template:

```yaml
---
title: Clear task name
category: category
priority: P0-P3
status: n
created_date: YYYY-MM-DD
---
```

Include next steps and link to the relevant goal.

### 5. Handle Unclear Items

If an item lacks context, priority, or a clear next step, ask about it instead of guessing.

### 6. Clear the Backlog

Remove processed items from BACKLOG.md.

### 7. Report

Summarize what was created:
- X new tasks created
- X duplicates flagged
- X items need clarification
- Current load: X P0, X P1, X P2 active tasks
