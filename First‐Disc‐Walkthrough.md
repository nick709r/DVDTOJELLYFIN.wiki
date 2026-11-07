# First Disc Walkthrough

This guide demonstrates a typical AutoDisc workflow.

---

# Step 1: Insert The Disc

Insert:

- Movie DVD
- TV DVD
- Audio CD

AutoDisc automatically begins detection.

---

# Step 2: Detection

AutoDisc inspects:

- Media type
- Disc structure
- Track information
- Labels
- Volume information

Example:

```text
Detected:
DVD Video
```

---

# Step 3: Classification

AutoDisc classifies content.

Example:

```text
Movie
Confidence: 94%
```

or

```text
TV Series
Confidence: 86%
```

---

# Step 4: Metadata Lookup

Configured providers are queried.

Potential matches appear automatically.

Example:

```text
The Matrix (1999)
Confidence: High
```

---

# Step 5: Review (If Needed)

If confidence is insufficient:

AutoDisc creates a review item.

You may:

- Select a candidate
- Search manually
- Refine search terms
- Override detection

---

# Step 6: Processing

Depending on media type:

## Movies

```text
MakeMKV
↓
FFmpeg
↓
Publish
```

## TV

```text
Rip
↓
TV Analysis
↓
Episode Mapping
↓
Publish
```

## Music

```text
Rip
↓
FLAC
↓
Tag
↓
Publish
```

---

# Step 7: Publishing

Output is published to the selected destination profile.

Examples:

```text
Movies/
```

```text
TV Shows/
```

```text
Music/
```

---

# Step 8: History

Completed jobs appear in:

Activity
History
Audit Logs

for future reference.

---

# Congratulations

You have successfully processed your first disc.