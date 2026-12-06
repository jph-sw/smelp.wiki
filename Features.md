- Workspaces and projects, with guest, member and admin roles
- A board for each project, with your own states and drag and drop
- Work items with types (task, bug, story, epic), assignees, sub-items, relations, links, attached files and an activity timeline
- Rich-text descriptions and comments, with @mentions and emoji reactions, and an inbox for what needs you
- "My work" on the home page, workspace-wide search, a list view and an activity feed
- Cycles to plan time-boxed work, and modules to group work into features
- Archiving finished projects
- Connecting a GitHub repository, so branches, commits and pull requests that mention a work item show on it
- Signed outbound webhooks, so CI, bots and scripts hear about changes to work items
- Importing projects from a Jira CSV export
- Invite links, closed sign-up and password reset that work without a mail server
- Two-factor sign-in with an authenticator app, with one-time recovery codes
- Passkeys, to sign in with a fingerprint, face, screen lock or security key
- An optional public mode, where anyone can read the public projects of public workspaces without an account
- Optional sign-in with one or more OpenID Connect providers (Google, GitLab, Authentik, Keycloak and others)
- Optional email over any SMTP server, with email verification when public sign-up is open
- An MCP server, so AI agents can find, file and update work items as you
- Works on phones

The look is plain for now: the components are built on [ui-sdk](https://ui-sdk.dev) with its default styles, and a proper design is next.
