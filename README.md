# Lead Support Automation System (n8n)

This project is an automated Lead Support workflow built using n8n.

It processes incoming webhook requests, validates data, stores leads, routes high-priority requests, sends notifications, handles failures, prevents duplicates, and generates a daily digest report.

---

# Features Implemented

## 1. Lead Validation
- Checks required fields:
  - name
  - email
  - message
- Invalid leads are rejected
- Invalid email format detection
- Basic spam keyword detection

---

## 2. Lead Enrichment
- Uses provided company name
- If company is missing, infers company from email domain

Example:
prajeeth@openai.com → openai

---

## 3. Lead Storage
- Stores valid leads in Google Sheets
- Separate Failed_Leads sheet for invalid requests

---

## 4. Routing Logic

### High Urgency Leads
- Sends Slack alert
- Creates Trello card

### Normal Leads
- Sends confirmation email
- Logs status in Google Sheets

---

## 5. Daily Digest Workflow
Runs every day at 6 PM.

Digest contains:
- Lead count by urgency
- Lead count by product
- Top 5 recent leads

Digest is sent to Slack.

---

## 6. Idempotency (Duplicate Prevention)
- Prevents duplicate entries during webhook retries
- Same lead payload replayed multiple times stores only one record

---

## 7. Error Handling
- Failed requests stored in Failed_Leads sheet
- Stores:
  - payload
  - error reason
  - timestamp

---

## 8. Retry Handling
- Retry on Fail enabled for external integrations
  - Gmail
  - Slack
  - Trello

---

# Tech Stack

- n8n
- Google Sheets
- Slack
- Trello
- Gmail
- Hoppscotch

---

# Project Structure

## Main Workflow
Handles:
- webhook intake
- validation
- enrichment
- routing
- storage
- notifications

## Daily Digest Workflow
Handles:
- scheduled reporting
- Slack digest delivery

---

# Setup Instructions

## 1. Run n8n locally using Docker

Quick (single-container):

```bash
docker run -it --rm \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Recommended (docker-compose): create a `docker-compose.yml` with the following service and run `docker-compose up -d`:

```yaml
version: '3.7'
services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    volumes:
      - ~/.n8n:/home/node/.n8n
    restart: unless-stopped
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      # Optionally set these for basic auth or SMTP, credentials, etc.
      # - N8N_BASIC_AUTH_USER=user
      # - N8N_BASIC_AUTH_PASSWORD=pass
```

After starting, open `http://localhost:5678` to access the n8n editor.
