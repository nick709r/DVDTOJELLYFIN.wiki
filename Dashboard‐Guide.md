# Dashboard Guide

The Dashboard is the primary operational interface of AutoDisc.

It provides a real-time overview of system activity, disc processing status, review workload, metadata performance, and overall system health.

The Dashboard is designed to answer four questions at a glance:

1. What is AutoDisc doing right now?
2. Is anything waiting for review?
3. Are metadata providers working?
4. Is the system healthy?

---

# Dashboard Overview

The Dashboard provides visibility into every major subsystem within AutoDisc.

Key areas include:

- Current Activity
- Job Status
- Media Identification
- Metadata Providers
- Review Queue
- System Health
- Recent Activity

The dashboard updates automatically as processing progresses.

---

# Current Activity

The Current Activity panel displays the active processing state.

Examples include:

```text
Waiting For Disc
```

```text
Detecting Disc
```

```text
Classifying Media
```

```text
Looking Up Metadata
```

```text
Awaiting Review
```

```text
Ripping
```

```text
Converting
```

```text
Publishing
```

```text
Completed
```

Only one disc is processed at a time.

---

# Processing Pipeline

Every job moves through the pipeline:

```text
Detection
↓
Analysis
↓
Classification
↓
Metadata
↓
Review
↓
Processing
↓
Publishing
```

The Dashboard indicates the current stage.

---

# Media Identification Metrics

The Dashboard tracks identification statistics.

Examples include:

- Movies identified
- TV discs identified
- Audio CDs identified
- Automatic matches
- Manual matches
- Review-required matches

These metrics help measure how effectively metadata providers are identifying content.

---

# Provider Usage Metrics

Provider metrics track metadata performance.

Supported providers include:

- TMDB Movies
- TMDB TV
- TVDB
- MusicBrainz

Metrics include:

- Requests
- Successful matches
- Match percentage
- Failures
- Average response time

A high failure rate may indicate configuration issues.

---

# Review Queue Summary

The Dashboard displays pending review workload.

Review items may include:

- Movie identification
- TV identification
- Episode matching
- Metadata conflicts
- Publishing conflicts
- Failed jobs

Review items require user action before processing can continue.

---

# Recent Activity

Recent Activity shows:

- Completed jobs
- Failed jobs
- Review actions
- Publishing actions
- Recovery operations

This allows administrators to understand what AutoDisc has recently done without opening job history.

---

# Themes

The Dashboard supports all AutoDisc themes:

## Modern Dark

Default interface.

---

## Modern Light

High-contrast light theme.

---

## Windows 95 Classic

Windows 95 inspired interface.

---

## DOS Terminal

Terminal-style retro interface.

Themes affect presentation only.

All functionality remains identical.