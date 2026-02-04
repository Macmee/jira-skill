# Jira Skill for Claude Code

A [Claude Code](https://claude.ai/claude-code) skill that enables Claude to interact with Jira via the REST API.

## Features

- Create Jira tickets with fix versions
- Update fix versions on existing tickets
- Search for issues using JQL
- List projects and versions
- **Smart onboarding**: First-time setup walks you through credentials and project nicknames

## Installation

1. Create the skills directory if it doesn't exist:
   ```bash
   mkdir -p ~/.claude/skills/jira
   ```

2. Download the skill:
   ```bash
   curl -o ~/.claude/skills/jira/SKILL.md https://raw.githubusercontent.com/macmee/jira-skill/main/SKILL.md
   ```

3. Restart Claude Code or start a new session

## Usage

Just ask Claude to do Jira things:

- "Create a jira ticket for fixing the login bug"
- "Search jira for tickets assigned to me"
- "List versions for project MYPROJ"
- "Set fix version 1.2.0 on ticket MYPROJ-123"

On first use, Claude will:
1. Ask for your Jira credentials (email, API token, instance URL)
2. Test the credentials
3. Show your projects and ask about nicknames (e.g., "server" → BACKEND, "client" → FRONTEND)

After setup, you can use nicknames like "create a server ticket for..." and Claude will know which project you mean.

## Credentials

Credentials are stored locally in:
- `~/.jira_username`
- `~/.jira_token`
- `~/.jira_hostname`
- `~/.jira_project_nicknames` (optional)

Generate an API token at: https://id.atlassian.com/manage-profile/security/api-tokens

## License

MIT
