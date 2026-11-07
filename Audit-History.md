# Audit History

Audit History records important actions performed by AutoDisc and administrators.

The audit system provides a permanent historical record of significant events.

---

# Why Audit History Exists

Libraries evolve over time.

Metadata changes.

Episodes are corrected.

Content is replaced.

Without auditing, it becomes impossible to understand why certain decisions were made.

Audit History solves this problem.

---

# Recorded Events

Examples include:

- Metadata selection
- Review completion
- Manual matches
- Classification overrides
- Publishing actions
- Conflict decisions
- Replacement operations

---

# Review Auditing

Review records may contain:

- Timestamp
- Item
- Decision
- Administrator
- Result

These records make it possible to understand why processing continued.

---

# Conflict Auditing

Conflict actions generate audit records.

Examples:

```text
Keep Existing
```

```text
Keep Both
```

```text
Mark As Extras
```

```text
Replace Existing
```

Each decision becomes part of library history.

---

# Replacement Auditing

Replacement operations may record:

- Original content
- Replacement content
- Transaction identifiers
- Completion information
- Recovery information

This creates a complete replacement history.

---

# Administrative Actions

Important system actions may also be audited.

Examples:

- Configuration changes
- Metadata overrides
- Manual publishing actions
- Recovery operations

---

# Append-Only Design

Audit records are designed to be historical.

They exist to explain past decisions.

The historical record should remain understandable even years later.

---

# Benefits

Audit History provides:

## Accountability

Who made a decision?

---

## Troubleshooting

What changed?

---

## Conflict Investigation

Why does a file exist?

---

## Recovery Support

What state existed before recovery?

---

# Relationship To Provenance

Provenance tells you:

```text
Where media came from.
```

Audit History tells you:

```text
What happened to media over time.
```

Together they provide a complete historical record of library activity.