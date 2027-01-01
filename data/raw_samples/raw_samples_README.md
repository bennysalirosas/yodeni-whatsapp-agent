# Raw Media Samples (`data/raw_samples/`)

This directory is reserved for raw multimodal evaluation inputs used by **Yodeni** (`.ogg` WhatsApp voice notes and `.jpg` images of handwritten Hebrew notes, receipts, invoices, and business cards).

## Why Are the Media Files Not in Git?
Per project security and repository hygiene guidelines, heavy binary media files and samples containing potential PII are **excluded from Git** via `.gitignore` and stored in **Google Drive** instead.

## Dataset Reference
* **Storage Location:** Google Drive — `https://drive.google.com/drive/folders/1f9567SHAR1XBU9X_SBnGwRbqwNgYiL7l?usp=drive_link`
* **Contents:** 18 real-world media samples (`.ogg` audio recordings and `.jpg` scanned/camera documents).
* **Paired Evaluation Contract:** Mapped to the 13 locked scenarios in [`../eval_cases/gold_eval_cases-v2.json`](../eval_cases/gold_eval_cases-v2.json).
