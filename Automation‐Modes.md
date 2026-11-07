# Automation Modes

Automation Modes control how much decision-making AutoDisc performs automatically.

They determine when processing continues automatically and when user review is required.

---

# Available Modes

AutoDisc provides three automation levels:

1. Regular Auto
2. Full Auto
3. Review Based

---

# Regular Auto

Regular Auto is the recommended mode.

Workflow:

```text
Confident Match
↓
Continue Automatically
```

```text
Uncertain Match
↓
Review Queue
```

Benefits:

- Safe operation
- Minimal intervention
- Reliable results

Recommended for:

- Most users
- Home media servers
- Mixed collections

---

# Full Auto

Full Auto maximises automation.

Workflow:

```text
Disc
↓
Process
↓
Publish
↓
Continue
```

Failures are logged.

AutoDisc attempts to continue operation without user intervention.

Benefits:

- Minimum interaction
- High throughput
- Ideal for large collections

Trade-offs:

- Less review
- More automated decisions

---

# Review Based

Review Based mode prioritises verification over speed.

Workflow:

```text
Disc
↓
Review
↓
Approval
↓
Processing
```

Nothing proceeds until approved.

Benefits:

- Maximum control
- Manual verification
- Ideal for archives

Recommended for:

- Rare media
- Preservation workflows
- Curated collections

---

# Choosing A Mode

## Everyday Use

Recommended:

```text
Regular Auto
```

---

## Large Batch Processing

Recommended:

```text
Full Auto
```

---

## Preservation Projects

Recommended:

```text
Review Based
```

---

# Changing Automation Mode

Navigate:

```text
Settings
↓
Automation
```

Changes affect future jobs only.

Active jobs continue using the mode that existed when processing started.