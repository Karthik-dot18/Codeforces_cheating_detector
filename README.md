# Codeforces Cheating Detector

A Python-based tool that analyzes Codeforces user activity and flags **potentially suspicious behavior** using the Codeforces API.

## Features

* **Skipped Submission Detection** — Identifies contests with multiple skipped submissions across unique problems.
* **Rating Jump Detection** — Flags unusually large rating increases based on predefined thresholds.
* **Automated Report** — Combines both analyses into a simple report.

## How It Works

The detector fetches a user's data using the Codeforces API:

* `user.status` → Submission history
* `user.rating` → Rating history

It then applies heuristic rules to identify unusual patterns.

> **Note:** A flagged result does not prove cheating. It only indicates behavior that may warrant further investigation.

## Usage

```python
user_to_check = "Karthik1812"

detector = CheaterDetector(user_to_check)

detector.analyze_skipped_submissions()
detector.analyze_rating_jumps()

detector.report()
```

## Detection Rules

Currently, the detector flags:

* **3+ unique skipped problems** in a contest
* **+500 or more rating** when the previous rating is above 800
* **+200 or more rating** when the previous rating is above 1200
