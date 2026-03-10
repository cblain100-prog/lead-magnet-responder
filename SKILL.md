---
name: lead-magnet-responder
description: >
  Responds to LinkedIn post comments and sends a DM with a resource link to each commenter.
  Use when you want to distribute a lead magnet (guide, template, etc.) to people who comment on your LinkedIn post.
---

# Lead Magnet Responder — LinkedIn

Automates responding to comments on a LinkedIn lead magnet post and sending DMs with a resource link via the Unipile API.

## Prerequisites

- **Unipile account** with LinkedIn connected (https://unipile.com)
- **Configuration**: all variables set in `~/.env` (see `.env.example`)

The user must provide when launching:
  - The URL or ID of the LinkedIn post
  - The resource link to send via DM
  - (Optional) A keyword to filter relevant comments

## How It Works

The script runs in a loop and performs these actions in order:

### 1. Accept pending connection requests

Call the Unipile API to list and accept all pending LinkedIn connection invitations.

### 2. Fetch post comments

Call the Unipile API to list all comments on the LinkedIn post.

### 3. For each unprocessed comment

**If the person is connected:**
- Reply to the comment (using `MSG_REPLY_CONNECTED` template)
- Send a DM with the resource (using `MSG_DM` template)

**If the person is NOT connected:**
- Reply to the comment asking them to connect (using `MSG_REPLY_NOT_CONNECTED` template)
- On the next loop iteration, if the connection was accepted, send the DM

### 4. Wait between actions

**Delay: 20 seconds between each action** (comment reply, DM, invitation accept) to avoid LinkedIn restrictions.

### 5. Loop

Once all comments are processed, wait 2 minutes then restart to handle new comments. Continue until the user asks to stop.

---

## Message Templates

**The user MUST define their own message templates in `~/.env` before launching.** There are no default messages — this is intentional so each person writes messages that match their tone and audience.

Three templates to configure:

1. **`MSG_REPLY_CONNECTED`** — Comment reply when the person is already connected (you can send them a DM)
2. **`MSG_REPLY_NOT_CONNECTED`** — Comment reply when the person is NOT connected (ask them to connect first)
3. **`MSG_DM`** — The DM containing the resource link

**If any template is empty, the skill must stop and ask the user to configure it.**

### Available variables (auto-replaced at runtime)

- `{prenom}` — Commenter's first name (from their LinkedIn profile via Unipile)
- `{ressource}` — The resource link provided at launch
- `{name}` — User's first name (from `YOUR_NAME` in .env)
- `{community}` — User's community link (from `COMMUNITY_LINK` in .env, if set)

Use `\n` for line breaks in templates.

If `COMMUNITY_LINK` is set in .env, append the community link to the DM automatically.

---

## Technical Implementation

### Loading configuration

Load all variables from `~/.env`:
```bash
export $(grep -v '^#' ~/.env | grep -v '^$' | xargs)
```

Required variables: `UNIPILE_API_KEY`, `UNIPILE_BASE_URL`, `UNIPILE_ACCOUNT_ID`, `LINKEDIN_PROFILE_ID`, `YOUR_NAME`, `MSG_REPLY_CONNECTED`, `MSG_REPLY_NOT_CONNECTED`, `MSG_DM`

Optional: `COMMUNITY_LINK`

**IMPORTANT**: `source ~/.env` does NOT export variables. Always use `export $(grep ...)`.

To pass the API key to Python, save to a temp file:
```bash
echo "$UNIPILE_API_KEY" > /tmp/.unipile_key
# Python reads this file, then deletes it when done
```

### API Endpoints

**Common headers:**
```
X-API-KEY: ${UNIPILE_API_KEY}
Content-Type: application/json
Accept: application/json
```

**Endpoints used:**

1. **List accounts**: `GET /api/v1/accounts`
   - Use this to verify your account_id and retrieve your LinkedIn profile ID
2. **Get post comments**: `GET /api/v1/posts/{post_urn_encoded}/comments?account_id={account_id}&limit=100`
   - post_id must be URL-encoded URN: `urn%3Ali%3Aactivity%3A{id}`
   - Pagination via `cursor` in response
   - Comments contain `reply_counter` and `author_details.network_distance` (DISTANCE_1 = connected)
3. **Reply to a comment**: `POST /api/v1/posts/{post_id}/comments`
   - Body: `{"text": "...", "account_id": "{account_id}", "reply_to": "{comment_id}"}`
   - WARNING: the endpoint `/{comment_id}/reply` does NOT exist. Use `reply_to` in the body.
4. **Send a DM**: `POST /api/v1/chats`
   - Body: `{"attendees_ids": ["{profile_id}"], "account_id": "{account_id}", "text": "..."}`
5. **List conversations**: `GET /api/v1/chats?account_id={account_id}&limit=100`
   - Field `attendee_provider_id` = LinkedIn ID of the other person
   - Pagination via `cursor`

**JSON parsing note**: Always use `json.loads(data, strict=False)` in Python because Unipile responses sometimes contain invalid control characters.

### Deduplication Logic

**Avoid duplicate DMs** (CRITICAL):
1. Paginate ALL existing conversations (`GET /api/v1/chats`)
2. Extract `attendee_provider_id` from each conversation
3. Exclude these IDs from the DM send list
4. Also exclude comments with `reply_counter > 0` from the reply list

**Avoid duplicate replies**: Use `reply_counter` on each comment. If > 0, already replied.

### Error Handling

- If an API call fails (rate limit, network error): wait 60 seconds then retry
- If a DM fails because the person is not connected: mark for next loop iteration
- Log every action (comment replied, DM sent, error) so the user can track progress

### Progress Report

After each complete loop, display a summary:
```
Loop [N] complete:
- Invitations accepted: X
- Comments processed: X
- DMs sent: X
- Waiting for connection: X
- Errors: X
```

---

## Usage

When the user says "respond to lead magnet comments" or "launch lead magnet script":

1. Ask for the LinkedIn post URL (if not provided)
2. Ask for the resource link to send (if not provided)
3. Load configuration from ~/.env
4. Validate that all required variables are set
5. Start the loop
6. Report progress after each iteration

Users can customize message templates in their `~/.env` before launching.
