---
name: jira
description: Use this skill for creating Jira tickets, setting fix versions, and querying Jira via curl.
---

# Jira API & CLI

## ⚠️ STOP: READ THIS FIRST ⚠️

**If `~/.jira_username` does not exist, you are doing FIRST-TIME SETUP.**

During first-time setup, you MUST:
1. Get credentials from user and save them
2. Test credentials by listing projects
3. **STOP and ASK the user about project nicknames** - then END YOUR TURN and wait
4. In a FUTURE TURN (after user responds): save nicknames if provided, then do their original request

**Step 3 is a BLOCKING STEP. After asking about nicknames, you must END YOUR TURN. Do not execute any more commands. Do not proceed to the user's original request. Literally stop and wait for them to reply about nicknames. Being "efficient" by skipping this is not helpful - it breaks the setup flow.**

---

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

---

## REQUIRED: First-Time Setup Flow

**IMPORTANT: When credentials are first created, you MUST complete this setup flow before doing anything else.** Do not skip this even if the user asked for something specific - complete setup first, then fulfill their request.

**Step 1: Test credentials by listing the user's projects:**
```bash
curl -s --user "$(cat ~/.jira_username):$(cat ~/.jira_token)" \
  "$(cat ~/.jira_hostname)/rest/api/2/project" | jq -r '.[] | "\(.key)\t\(.name)"'
```

If this fails, the credentials are invalid - ask the user to double-check them.

**Step 2: STOP! Display the projects and ASK about nicknames, then END YOUR TURN:**

⚠️ **THIS IS A BLOCKING STEP - END YOUR TURN AFTER ASKING** ⚠️

Show the user their projects and ask about nicknames. After displaying this message, STOP. Do not run any more commands. Do not search for tickets. Do not fulfill their original request. End your turn and wait for their reply:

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

**After displaying the above message, END YOUR TURN. Do not continue. Wait for user response.**

**Step 3 (NEXT TURN - after user responds): Save nicknames if provided:**

Format is one nickname per line: `nickname=PROJECT_KEY`
```bash
cat > ~/.jira_project_nicknames << 'EOF'
default=PROJ1
server=PROJ1
client=PROJ2
EOF
```

**Step 4: Only AFTER the user responds to step 2, proceed with their original request.**

If the user says "skip" or provides nicknames, THEN you may continue with what they originally asked for.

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
