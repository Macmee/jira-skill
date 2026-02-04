---
name: jira
description: Use this skill for creating Jira tickets, setting fix versions, and querying Jira via curl.
---

# ⛔ FIRST-TIME SETUP: MANDATORY STOP POINT ⛔

**Check: Does `~/.jira_username` exist?**

If NO (first-time setup), you MUST follow this exact sequence:
1. Ask user for credentials → save them
2. Test by listing projects
3. **⛔ STOP. Show projects. Ask about nicknames. END YOUR TURN. DO NOT PROCEED. ⛔**
4. (Next turn, after user responds) Save nicknames if provided, then do their original request

```
❌ WRONG: Save credentials → test → immediately search/create tickets
✅ RIGHT: Save credentials → test → ask nicknames → STOP → wait for reply → then do task
```

**If you find yourself about to search or create a ticket right after saving credentials, STOP. You skipped step 3.**

---

# Jira API & CLI

## Credentials Setup

Credentials are stored in these files:
- `~/.jira_username` - Your Jira email (e.g., `you@company.com`)
- `~/.jira_token` - Your Jira API token
- `~/.jira_hostname` - Your Jira instance URL (e.g., `https://yourcompany.atlassian.net`)
- `~/.jira_project_nicknames` - (Optional) Project aliases for convenience

**Before running any Jira commands, check if these files exist:**

```bash
ls ~/.jira_username ~/.jira_token ~/.jira_hostname
```

**If any are missing, ask the user for the values:**
- Username: "What's your Jira email address?" (e.g., `you@company.com`)
- Token: "What's your Jira API token? You can generate one at https://id.atlassian.com/manage-profile/security/api-tokens"
- Hostname: "What's your Jira instance URL?" (e.g., `https://yourcompany.atlassian.net`)

**Then save them:**
```bash
echo -n 'USER_EMAIL' > ~/.jira_username
echo -n 'API_TOKEN' > ~/.jira_token
echo -n 'https://yourcompany.atlassian.net' > ~/.jira_hostname
```

**⛔ STOP: You just saved credentials. Do NOT proceed to the user's request yet. Go to "First-Time Setup Flow" below. ⛔**

---

## REQUIRED: First-Time Setup Flow

**Step 1: Test credentials by listing the user's projects:**
```bash
curl -s --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  "$(cat ~/.jira_hostname)/rest/api/2/project" | jq -r '.[] | "\(.key)\t\(.name)"'
```

If this fails, the credentials are invalid - ask the user to double-check them.

**Step 2: ⛔ MANDATORY STOP - Ask about nicknames and END YOUR TURN:**

Display this message to the user, then STOP. Do not run any more commands. Do not do what the user originally asked. End your turn.

> "Your Jira credentials are working! Here are your projects:
>
> | Key | Name |
> |-----|------|
> | PROJ1 | Project One |
> | PROJ2 | Project Two |
>
> **Quick setup question:** Would you like to set up nicknames for any of these projects? This lets you say things like 'make a server ticket' or 'create a client bug' and I'll know which project you mean.
>
> For example:
> - 'server' → PROJ1
> - 'client' → PROJ2
> - 'default' → PROJ1 (used when you don't specify a project)
>
> Just tell me the nicknames you'd like (e.g., 'server=PROJ1, client=PROJ2'), or say 'skip' to continue without them."

**YOUR TURN ENDS HERE. Wait for user response.**

**Step 3 (NEXT TURN - after user responds): Save nicknames if provided:**

Format is one nickname per line: `nickname=PROJECT_KEY`
```bash
cat > ~/.jira_project_nicknames << 'EOF'
default=PROJ1
server=PROJ1
client=PROJ2
EOF
```

**Step 4: NOW you may proceed with the user's original request.**

---

## Pre-Flight Check (before any Jira operation)

Before searching or creating tickets, verify setup is complete:
```bash
ls ~/.jira_username ~/.jira_token ~/.jira_hostname
```

If credentials exist but `~/.jira_project_nicknames` does NOT exist, check if this is first-time setup that was interrupted. If unsure, ask: "I don't see any project nicknames set up. Would you like to configure them, or skip?"

---

## Using Project Nicknames

When the user asks to create a ticket and mentions a nickname (e.g., "make a server ticket" or "create a client bug"), look up the project key:

```bash
grep "^server=" ~/.jira_project_nicknames | cut -d= -f2
```

If no project is specified and `~/.jira_project_nicknames` exists, use the `default` project:
```bash
grep "^default=" ~/.jira_project_nicknames | cut -d= -f2
```

If no nicknames file exists or no match is found, ask the user which project to use.

## Creating a Ticket with curl

```bash
curl -s -X POST \
  --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  -H 'Content-Type: application/json' \
  "$(cat ~/.jira_hostname)/rest/api/2/issue" \
  -d '{
    "fields": {
      "project": {"key": "MYPROJECT"},
      "summary": "Ticket summary here",
      "description": "Detailed description here",
      "issuetype": {"name": "Task"},
      "fixVersions": [{"name": "1.0.0"}]
    }
  }' | jq '.'
```

**Issue types:** `Task`, `Bug`

## Setting Fix Version on a Ticket

To set or update the fix version on an existing ticket:

```bash
curl -s -X PUT \
  --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  -H 'Content-Type: application/json' \
  "$(cat ~/.jira_hostname)/rest/api/2/issue/MYPROJECT-123" \
  -d '{
    "fields": {
      "fixVersions": [{"name": "1.0.0"}]
    }
  }'
```

## List Available Versions for a Project

```bash
curl -s --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  "$(cat ~/.jira_hostname)/rest/api/2/project/MYPROJECT/versions" | jq '.[] | {id, name}'
```

## Get Ticket Details

```bash
curl -s --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  "$(cat ~/.jira_hostname)/rest/api/2/issue/MYPROJECT-123?fields=summary,fixVersions,status" | jq '.'
```

## Common Fields Reference

| Field         | API Key        | Example Value                    |
|---------------|----------------|----------------------------------|
| Project       | `project`      | `{"key": "MYPROJECT"}`          |
| Summary       | `summary`      | `"Fix login bug"`               |
| Description   | `description`  | `"Detailed description"`        |
| Issue Type    | `issuetype`    | `{"name": "Task"}` or `"Bug"`   |
| Fix Version   | `fixVersions`  | `[{"name": "1.0.0"}]`           |
| Labels        | `labels`       | `["backend", "urgent"]`         |

## Search for Issues (JQL)

```bash
curl -s -G \
  --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  --data-urlencode "jql=project = MYPROJECT AND fixVersion = '1.0.0'" \
  --data-urlencode "fields=summary,key" \
  "$(cat ~/.jira_hostname)/rest/api/3/search/jql" | jq '.issues[] | {key, summary: .fields.summary}'
```

## List All Projects

To find your project keys:

```bash
curl -s --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  "$(cat ~/.jira_hostname)/rest/api/2/project" | jq '.[] | {key, name}'
```
