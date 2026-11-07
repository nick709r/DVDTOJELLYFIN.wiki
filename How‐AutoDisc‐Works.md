# How AutoDisc Works

AutoDisc transforms physical media into organized digital libraries.

This page explains the complete system workflow.

---

# High Level Workflow

```text
Disc Inserted
↓
Detection
↓
Analysis
↓
Classification
↓
Metadata Lookup
↓
Review
↓
Processing
↓
Publishing
```

---

# Detection

AutoDisc watches the optical drive.

When media is inserted:

- Drive status is verified
- Media type is identified
- Processing begins

---

# Analysis

The disc is examined.

Examples:

Movies:
- Runtime
- Track structure
- Video streams

TV:
- Multiple episodes
- Consistent runtimes
- Disc labels

Music:
- Track count
- Disc structure
- CD identifiers

---

# Classification

AutoDisc decides:

```text
Movie
TV Series
Music CD
Unknown
```

Classification records include confidence values and evidence.

---

# Metadata Lookup

AutoDisc searches configured providers.

Examples:

Movies:
- TMDB

TV:
- TVDB
- TMDB TV

Music:
- MusicBrainz

---

# Review

Review occurs whenever confidence falls below acceptable thresholds.

Examples:

- Unknown movie
- Ambiguous TV series
- Episode conflicts
- Missing metadata

---

# Processing

Media extraction occurs.

Examples:

Movies:

```text
MakeMKV
↓
FFmpeg
```

Music:

```text
cdparanoia
↓
FLAC
```

---

# Publishing

Completed media is published according to destination profiles.

Examples:

```text
Movies/Movie Name (Year)
```

```text
TV Shows/Series Name/Season 01
```

```text
Music/Artist/Album
```

---

# Provenance

Publishing records:

- Disc identity
- Source title
- Review decisions
- Publication timestamps

This data supports:

- Auditing
- Conflict resolution
- Recovery
- Replacement workflows

---

# Core Philosophy

AutoDisc follows three rules:

## Never Silently Guess

Uncertain results enter review.

---

## Never Silently Overwrite

Conflicts require explicit action.

---

## Never Throw Away Recoverable Work

Staging, provenance and replacement systems are designed to preserve work whenever possible.