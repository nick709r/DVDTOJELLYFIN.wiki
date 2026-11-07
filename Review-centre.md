# Review Centre

The Review Centre is AutoDisc's primary decision-making interface.

Whenever confidence becomes insufficient for safe automation, processing pauses and the item enters review.

The Review Centre ensures that uncertain information never silently enters the library.

---

# Core Philosophy

AutoDisc follows a simple rule:

> Never silently guess.

Review exists whenever the system needs human confirmation.

---

# Review Workflow

General workflow:

```text
Disc Detected
↓
Analysis
↓
Metadata Lookup
↓
Review Required
↓
User Decision
↓
Confirm & Continue
↓
Processing Resumes
```

---

# Types Of Review Items

## Movie Identification

Used when:

- No confident movie match exists
- Multiple plausible movie matches exist
- User confirmation is required

Options:

- Select candidate
- Search again
- Enter title manually

---

# TV Identification

Used when:

- Series identification fails
- Season identification is uncertain
- Disc structure requires review

Options:

- Assign series
- Assign season
- Verify matches

---

# Episode Assignment

Used for episodic content.

Allows:

- Episode mapping
- Assignment verification
- Manual correction

---

# Music Review

Used when MusicBrainz cannot confidently identify a release.

Options:

- Choose release
- Enter metadata manually

---

# Conflict Resolution

Used when publishing conflicts occur.

Available actions may include:

```text
Keep Existing
Keep Both
Mark As Extras
Replace Existing
```

Depending on context.

---

# Failed Jobs

Failed processing operations enter review.

Examples:

- Metadata failure
- Ripping failure
- Publishing failure
- Provider failure

Users can investigate and retry.

---

# Confirm & Continue

Once review is complete:

```text
Confirm & Continue
```

returns the item to processing.

The job resumes from the next appropriate processing state.

---

# Review History

Review decisions become part of:

- Audit History
- Provenance Records
- Publication Records

Review actions remain traceable long-term.