# DocFlow: Document-to-Database Automation

An n8n workflow that turns incoming documents (invoices, receipts) into validated database records, with no manual typing.

> Status: planned. Nothing here is built yet.

## Purpose

Copying data from documents into a system by hand is slow and error-prone. DocFlow automates that path and sends anything it is unsure about to a person, so bad data does not silently reach the database.

It is also a portfolio project showing AI automation skills: workflow orchestration, API integration, data validation and failure handling.

## How it works

1. A document arrives through a webhook upload.
2. n8n checks the file type and size, and computes a file hash to detect duplicates.
3. The [DocExtract API](https://github.com/avishadilhara/DocExtract-API) returns structured fields.
4. Rules check the result: required fields, date formats, and whether line items add up to the total.
5. Records that pass go to PostgreSQL. Records that fail go to a review queue with the reason.
6. Errors are retried, then logged and reported.

```mermaid
flowchart LR
    A[Upload] --> B{Valid and new?}
    B -- No --> X[Reject with reason]
    B -- Yes --> C[DocExtract API]
    C --> D{Passes rules?}
    D -- Yes --> E[(PostgreSQL)]
    D -- No --> F[Review queue]
```

## Tech stack

| Part | Choice |
|---|---|
| Orchestration | n8n, self-hosted |
| Extraction | DocExtract API (Project 01) |
| Database | PostgreSQL |
| Local setup | Docker Compose |
| CI | GitHub Actions |

## Scope

**In:** invoices and receipts, webhook upload, validation, review queue, error logging.

**Out (for now):** email ingestion, more document types, user accounts, a custom review UI.

## Definition of done

- [ ] `docker compose up` starts n8n and PostgreSQL from a clean clone
- [ ] Workflow JSON is exported into the repo, without credentials
- [ ] Uploading the same file twice creates only one record
- [ ] An API outage leads to retries and a logged failure, not a lost document
- [ ] A labelled set of 20+ synthetic documents reports field accuracy and how often wrong data was accepted
- [ ] The demo states its attempt limits

## Cost and data

The target is zero cost. Free-tier limits and the demo host still need to be checked. Use synthetic documents only, never real customer data.
