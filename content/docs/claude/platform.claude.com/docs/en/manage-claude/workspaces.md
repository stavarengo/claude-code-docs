---
title: Workspaces
url: https://platform.claude.com/docs/en/manage-claude/workspaces
description: Organize API keys, manage team access, and control costs with workspaces.
---

Workspaces provide a way to organize your API usage within an organization. Use workspaces to separate different projects, environments, or teams while maintaining centralized billing and administration.

## How workspaces work

Every organization has a **default workspace** that cannot be renamed, archived, or deleted. It has no member list of its own, because access to it follows each member’s organization role. When you create additional workspaces, you can assign members, service accounts, Developer API keys, and resource limits to each one.

Key characteristics:

* **Workspace identifiers** use the `wrkspc_` prefix (for example, `wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ`).

* **Maximum 1,000 workspaces** for each organization by default (archived workspaces and the default workspace don’t count). Creating a workspace at the limit returns a `400` error with the message `Workspace limit reached`. Contact your account team if you need more.

* **The default workspace** has a `wrkspc_` ID like any other workspace:

  * API responses carry that ID in the [`anthropic-workspace-id` response header](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#identify-the-workspace-behind-an-api-response). [Get Workspace](https://platform.claude.com/docs/en/api/organization/workspaces/retrieve?sdk_languages=cli) and [Update Workspace](https://platform.claude.com/docs/en/api/organization/workspaces/update?sdk_languages=cli) accept it, but Update Workspace rejects a new name for the default workspace.
  * [List Workspaces](https://platform.claude.com/docs/en/api/organization/workspaces/list?sdk_languages=cli) includes the default workspace only when you pass `include_default=true`.
  * The [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli) reports its usage and cost under that ID. The legacy [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api?sdk_languages=cli) reports show `null` for its `workspace_id`.
  * For a Developer API key scoped to the default workspace, the key’s `scope` field carries that ID.

* **Developer API keys** are scoped to one workspace or to the organization. A key scoped to a workspace can only access resources within that workspace. With a key scoped to the organization, send a [workspace ID header](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#select-a-workspace) on each Claude API request to choose the workspace. For the key types, see [Key types](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types) on the Developer API keys page.

### Claude Code workspace

When a member of your organization first signs in to [Claude Code](https://code.claude.com/docs/en/overview) with their Claude Console account, Anthropic automatically creates a **Claude Code** workspace in the organization and adds that member to it. Every subsequent member who signs in to Claude Code is added the same way.

The Claude Code workspace keeps Claude Code traffic separate from your other API workloads:

* Claude Code mints a per-user API key in this workspace at sign-in. You cannot create keys in it manually from the Console.
* A Claude Code key stops working if its owner is removed from the workspace or organization, unlike a workspace key.
* Claude Code usage is rate-limited separately, and admins can cap its share of the organization’s limits under [Rate limits in the Claude Console](https://platform.claude.com/spending/rate-limits).
* It is the only workspace that supports per-user monthly spend limits.

<Warning>
  Archiving the Claude Code workspace disables Claude Code sign-in through Console billing for the whole organization.
</Warning>

## Workspace roles and permissions

Members can have different roles in each workspace, allowing fine-grained access control.

| Role | Permissions |
| ----- | ----- |
| Workspace User | Use playground only |
| Workspace Limited Developer | Create and manage API keys, use the API (with some limits in the Claude Console, listed after this table) |
| Workspace Developer | Create and manage API keys, use the API |
| Workspace Admin | Manage workspace settings and members (adding service accounts also requires the organization developer or admin role) |
| Workspace Billing | View workspace billing information (inherited from organization billing role) |

The following limits apply only to the Claude Console’s interface, not to the API. In the Console, a Workspace Limited Developer cannot:

* Open or start sessions, open memory stores, or manage deployments for [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview?sdk_languages=cli)
* Download or delete files on the [Files](https://platform.claude.com/files) page

These limits help keep members from seeing session content by accident. They aren’t a security control. With an API key or [`ant auth login`](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/authentication?sdk_languages=cli#interactive-login), a Workspace Limited Developer has the same access as a Workspace Developer. In the Admin API, the Workspace Limited Developer role is `workspace_restricted_developer`.

### Role inheritance

* **Organization admins** automatically receive Workspace Admin access to all workspaces.
* **Organization billing members** automatically receive Workspace Billing access to all workspaces.
* **Organization users and developers** must be explicitly added to each workspace.
* **Service accounts** are added to workspaces on the [Service accounts](https://platform.claude.com/keys/service-accounts) page (`platform.claude.com/keys/service-accounts`) in the Claude Console: select **Add to workspace** in the account’s menu or on its own page. To see the accounts in one workspace, filter the list by workspace. To add one, you must be an organization admin, or an organization developer who is a Workspace Admin in that workspace.

<Note>
  The Workspace Billing role cannot be manually assigned. It’s inherited from having the organization billing role.
</Note>

### Key creation by role

Workspace Limited Developers, Workspace Developers, and Workspace Admins can create two [key types](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types) in their workspace: personal keys and legacy workspace keys. The [Claude Code workspace](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#claude-code-workspace) is an exception. A member’s [organization role](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#organization-roles-and-permissions) determines whether they can create service account keys, keys for the default workspace, or keys scoped to the organization. See [Who can create which key](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#who-can-create-which-key) on the Developer API keys page.

### Access on cloud platforms

On the following platforms, your cloud provider’s identity and access management (IAM) controls who can call the API in a workspace. You don’t assign members or [workspace roles](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#workspace-roles-and-permissions), even in the Claude Console.

* **Claude Platform on AWS:** A request names its workspace in the `anthropic-workspace-id` header. IAM policies that name the workspace’s [Amazon Resource Name (ARN)](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws?sdk_languages=cli#workspace-scoping) grant or deny access to that workspace.

  * If you use a workspace for each of your customers, these policies can limit each IAM principal to one customer’s workspace.
  * A Claude Console session covers the whole organization, and some Console pages [bypass IAM checks](https://platform.claude.com/docs/en/api/claude-platform-on-aws-iam-actions?sdk_languages=cli#console-access).

* **Claude Models on Google Cloud (Anthropic managed):** A request names its workspace in the [base URL](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed?sdk_languages=cli#making-requests). You grant [IAM roles](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed?sdk_languages=cli#iam-roles) on your Google Cloud project, so a role applies to every workspace in that project.

  * Workspaces in that project keep resources apart, but they don’t limit who can read, use, or manage those resources.
  * When people or services must not reach certain resources, keep those resources in a separate project. Each project has its own Anthropic organization, so repeat the [account setup](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed?sdk_languages=cli#set-up-your-account) in each project, starting from step 2 (enabling the services).
  * If you use a workspace for each of your customers, separation depends on your application sending the right workspace ID.

## Managing workspaces

<Note>
  Only organization admins can create workspaces. Organization users and developers must be added to workspaces by an admin.
</Note>

### Using the Console

Create and manage workspaces on the [Workspaces](https://platform.claude.com/settings/workspaces) page in the Claude Console.

#### Create a workspace

<Steps>
  <Step title="Open workspace settings">
    In the Claude Console, go to the [Workspaces](https://platform.claude.com/settings/workspaces) page (`platform.claude.com/settings/workspaces`).
  </Step>

  <Step title="Open the Create workspace page">
    Click **Create workspace** to open the [Create workspace](https://platform.claude.com/settings/workspaces/new) page (`platform.claude.com/settings/workspaces/new`) in the Console.
  </Step>

  <Step title="Configure the workspace">
    Enter a workspace name and select a color for visual identification.
  </Step>

  <Step title="Create the workspace">
    Click **Create workspace** to finalize.
  </Step>
</Steps>

<Tip>
  To switch between workspaces in the Console, open a page that belongs to a workspace, such as [Files](https://platform.claude.com/files) (`platform.claude.com/files`), and use the workspace picker in the sidebar.
</Tip>

#### Edit workspace details

To modify a workspace’s name or color:

1. Select the workspace from the list.
2. Open the **More actions** menu (three dots) and select **Edit details**.
3. Update the name or color and save your changes.

<Note>
  The default workspace cannot be renamed, archived, or deleted.
</Note>

#### Add members to a workspace

1. In the Claude Console, go to the [Members](https://platform.claude.com/settings/members) page (`platform.claude.com/settings/members`).
2. Click **Add to workspace**.
3. Select the workspace, the organization member to add, and their [workspace role](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#workspace-roles-and-permissions).
4. Click **Add to workspace** to confirm.

#### Remove members from a workspace

1. On the [Members](https://platform.claude.com/settings/members) page in the Claude Console, select the workspace from the **Workspace** dropdown menu. If it shows **All**, **Remove member** removes the member from your organization instead.
2. At the end of the member’s row, open the **More actions** menu (three dots) and select **Remove member**.
3. Click **Remove** to confirm.

<Note>
  Organization admins and billing members cannot be removed from workspaces while they hold those organization roles.
</Note>

#### Set workspace limits

You set a workspace’s spend limits and rate limits on different Console pages. For the steps, see [Setting workspace limits](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#setting-workspace-limits).

#### Archive a workspace

<Warning>
  Archiving a workspace can’t be undone. Within seconds, it archives every Developer API key created for that workspace. Keys scoped to the organization can no longer act in the workspace.
</Warning>

If you archive the Claude Code workspace, members of your organization can no longer sign in to Claude Code through Console billing. See this page’s [Claude Code workspace](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#claude-code-workspace) section.

To archive a workspace, open its **More actions** menu (three dots) and select **Archive workspace**. Archiving deactivates the workspace and keeps its historical data for reporting.

The Admin API still lists the workspace’s keys, marked as archived.

### Using the Admin API

Programmatically manage workspaces using the [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli).

<Check>
  **Admin API credentials required.** These endpoints are part of the Admin API.
</Check>

Authenticate with an [Admin API key](https://platform.claude.com/docs/en/manage-claude/admin-api-keys?sdk_languages=cli) or an OAuth token with the `org:admin` scope. You can also use a personal or service account key scoped to the organization. A personal or service account key has the permissions of its user or service account. Keys scoped to a single workspace, including workspace keys, don’t work. See the Admin API page’s [Authentication](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#authentication) section.

On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, use the platform’s base URL and credentials instead. See the Admin API page’s [Cloud platforms](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#cloud-platforms) section.

The following examples read the Admin API key from the `ANTHROPIC_API_KEY` environment variable. The SDK exposes these endpoints under `client.organization.workspaces`.

Create a workspace:

<CodeGroup>
  ```bash CLI
  ant organization:workspaces create --name Production
  ```
</CodeGroup>

List workspaces:

<CodeGroup>
  ```bash CLI
  ant organization:workspaces list --limit 10 --include-archived=false
  ```
</CodeGroup>

Archive a workspace:

<CodeGroup>
  ```bash CLI
  ant organization:workspaces archive \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
  ```
</CodeGroup>

For complete parameter details and response schemas, see the [Workspaces API reference](https://platform.claude.com/docs/en/api/organization/workspaces/retrieve?sdk_languages=cli).

### Managing workspace members

Add a member to a workspace:

<CodeGroup>
  ```bash CLI
  ant organization:workspaces:members add \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --workspace-role workspace_developer
  ```
</CodeGroup>

Update a member’s role:

<CodeGroup>
  ```bash CLI
  ant organization:workspaces:members update \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --workspace-role workspace_admin
  ```
</CodeGroup>

Remove a member from a workspace:

<CodeGroup>
  ```bash CLI
  ant organization:workspaces:members remove \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
  ```
</CodeGroup>

For complete parameter details, see the [Workspace Members API reference](https://platform.claude.com/docs/en/api/organization/workspaces/members/retrieve?sdk_languages=cli).

## API keys and resource scoping

Apart from organization-level requests, such as Admin API requests, every request runs in exactly one workspace. It can only access resources within that workspace. Which workspace a key’s requests run in depends on the key’s type and scope: see [Key types](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types) on the Developer API keys page.

On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, these key types don’t apply. The request names the workspace, as [Access on cloud platforms](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#access-on-cloud-platforms) describes.

Resources scoped to workspaces include:

* **Files** created through the [Files API](https://platform.claude.com/docs/en/build-with-claude/files?sdk_languages=cli)
* **Message Batches** created through the [Batch API](https://platform.claude.com/docs/en/build-with-claude/batch-processing?sdk_languages=cli)
* **Skills** created through the [Skills API](https://platform.claude.com/docs/en/build-with-claude/skills-guide?sdk_languages=cli)

[Prompt caches](https://platform.claude.com/docs/en/build-with-claude/prompt-caching?sdk_languages=cli) are also isolated by workspace on the Claude API and on [some cloud platforms](https://platform.claude.com/docs/en/build-with-claude/prompt-caching?sdk_languages=cli#cache-storage-and-sharing).

Some resources are managed differently:

* **[MCP tunnels](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview?sdk_languages=cli)** are managed with a `workspace:manage_tunnels` OAuth token obtained through [Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation?sdk_languages=cli), not an API key.

  * Tunnels are created in a workspace. The Console **MCP tunnels** list and the MCP server picker for Claude Managed Agents show tunnels in the current workspace only.
  * The cap of 10 active tunnels applies organization-wide.
  * In the Claude Console, managing tunnels requires the admin organization role. Organization developers can view tunnels there but not change them.

* **Workspaces** themselves and **organization members** are managed at the organization level through the [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli). For the credentials it accepts, see [Using the Admin API](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#using-the-admin-api).

To find a workspace’s ID, use either of these:

* The **ID** column on the [Workspaces](https://platform.claude.com/settings/workspaces) page in the Claude Console. The page lists the default workspace too.
* [List Workspaces](https://platform.claude.com/docs/en/api/organization/workspaces/list?sdk_languages=cli) in the Admin API. It includes the default workspace only when you pass `include_default=true`.

## Identify the workspace behind an API response

Claude API responses include an `anthropic-workspace-id` header alongside the `request-id` and `anthropic-organization-id` [response headers](https://platform.claude.com/docs/en/api/overview?sdk_languages=cli#response-headers). Its value is the `wrkspc_`-prefixed ID of the workspace that the request’s API key or access token resolved to, including when that workspace is the default workspace. For example, a successful response includes headers like these:

```http
HTTP/1.1 200 OK
request-id: req_018EeWyXxfu5pfWkrYcMdjWG
anthropic-organization-id: 0d0e7a3b-52f1-4c7e-9a51-3f6f2f7c1b9e
anthropic-workspace-id: wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
```

The header is absent when the credential doesn’t resolve to a workspace (for example, on Admin API requests) or when the request fails before authentication completes, such as a 401 error.

The following examples send a Messages API request and read the workspace ID from the response headers. Set `ANTHROPIC_API_KEY` to a key scoped to a single workspace (see [Developer API key scope](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#scope)), not to an Admin API key:

<CodeGroup>
  ```bash CLI
  # --debug prints the HTTP response, including the Anthropic-Workspace-Id
  # header, to stderr
  ant --debug messages create \
    --model claude-opus-5-5 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```
</CodeGroup>

```text Output wrap
Workspace ID: wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
```

The same accessors read the header from other Claude API endpoints too, including the [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview?sdk_languages=cli) APIs. For example, read `anthropic-workspace-id` from the response that [creates a session](https://platform.claude.com/docs/en/managed-agents/sessions?sdk_languages=cli) to record which workspace the session belongs to.

With the workspace ID from a response, you can:

* Confirm which workspace’s usage, cost, and [rate limits](https://platform.claude.com/docs/en/api/rate-limits?sdk_languages=cli) the request counted toward
* Match it against the `workspace_id` field in [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli) rows, which carry this same ID for the default workspace
* Match it against the `scope` field of Developer API keys in the [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli), which carries the ID of the workspace that a key is scoped to, including the default workspace
* Pass it to [Get Workspace](https://platform.claude.com/docs/en/api/organization/workspaces/retrieve?sdk_languages=cli) with an [Admin API key](https://platform.claude.com/docs/en/manage-claude/admin-api-keys?sdk_languages=cli) to check whether it’s your default workspace, which comes back with `"name": "Default"`
* Find the request’s resources, such as sessions, files, message batches, and skills: look up the workspace’s name on the [Workspaces](https://platform.claude.com/settings/workspaces) page in the Claude Console, then select it in the workspace picker on a page such as [Files](https://platform.claude.com/files)

## Workspace limits

You can set custom spend and rate limits for each workspace to protect against overuse and ensure fair resource distribution.

### Setting workspace limits

Workspace limits can keep a workspace below your organization’s limits, but they can’t raise those limits:

* **Spend limits:** Cap monthly spending for a workspace. To set these, go to [Spend limits in the Claude Console](https://platform.claude.com/spending/spend-limits) (`platform.claude.com/spending/spend-limits`). Under **Workspace limits**, select the workspace from the dropdown menu. Then click **Set limit** or **Adjust limit** next to **Monthly spend limit**. If Anthropic bills your organization directly, you can also set up email alerts for when spending reaches an amount you choose: click **Add notification** or **Edit** next to **Email notifications**.
* **Rate limits:** Limit requests per minute, input tokens per minute, or output tokens per minute. To set these, go to [Rate limits in the Claude Console](https://platform.claude.com/spending/rate-limits), select the workspace from the **Workspace** dropdown menu, and click **Edit** next to a model.

<Note>
  - A spend limit on the default workspace is not available on [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed?sdk_languages=cli) or [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws?sdk_languages=cli).
  - If not set, workspace limits match the organization’s limits.
  - Organization-wide limits always apply, even if workspace limits add up to more.
</Note>

A spend limit on the default workspace might not count or stop some usage in that workspace. This includes usage from the Claude Console (such as playground) and from Claude Managed Agents sessions. It also includes Claude Code or Claude Desktop usage when a member signs in with a Claude Console account and uses the default workspace. Your organization’s [spend limit](https://platform.claude.com/docs/en/api/rate-limits?sdk_languages=cli#setting-your-own-spend-limit) applies to all of this usage.

For detailed information on rate limits and how they work, see [Rate limits](https://platform.claude.com/docs/en/api/rate-limits?sdk_languages=cli). You can also read your current organization and workspace rate limits and set workspace rate limits programmatically with the [Rate Limits API](https://platform.claude.com/docs/en/manage-claude/rate-limits-api?sdk_languages=cli), which stores a value above the organization’s limit but still enforces the lower of the two.

## Usage and cost tracking

Track usage and costs by workspace using the [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli):

<CodeGroup>
  ```bash CLI
  ant beta:organization:analytics:usage list \
    --starting-at 2026-09-01T00:00:00Z \
    --ending-at 2026-09-08T00:00:00Z \
    --time-bucket-width 1d \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --group-by workspace_id
  ```
</CodeGroup>

Usage and costs in the default workspace are reported under the default workspace’s own ID.

## Common use cases

### Environment separation

Create separate workspaces for development, staging, and production:

| Workspace | Purpose |
| ----- | ----- |
| Development | Testing and experimentation with lower rate limits |
| Staging | Pre-production testing with production-like limits |
| Production | Live traffic with full rate limits and monitoring |

### Team or department isolation

Assign workspaces to different teams for cost allocation and access control:

* **Engineering team** with developer access
* **Data science team** with their own API keys
* **Support team** with limited access for customer tools

These examples rely on [workspace roles](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#workspace-roles-and-permissions) and API keys, which work differently on Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS. Before you plan your workspaces, read [Access on cloud platforms](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#access-on-cloud-platforms).

### Project-based organization

Create workspaces for specific projects or products to track usage and costs separately.

## Best practices

<Steps>
  <Step title="Plan your workspace structure">
    Consider how you’ll organize workspaces before creating them. Think about billing, access control, and usage tracking needs.
  </Step>

  <Step title="Use meaningful names">
    Name workspaces clearly to indicate their purpose (for example, “Production - Customer Chatbot” or “Dev - Internal Tools”).
  </Step>

  <Step title="Set appropriate limits">
    Configure spend and rate limits to prevent unexpected costs and ensure fair resource distribution.
  </Step>

  <Step title="Audit access regularly">
    Review workspace membership periodically to ensure only appropriate users have access.
  </Step>

  <Step title="Monitor usage">
    Use the [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli) to track workspace-level consumption.
  </Step>
</Steps>

## FAQ

<AccordionGroup>
  <Accordion title="What’s the default workspace?">
    Every organization has a default workspace that cannot be renamed, archived, or deleted. For how it differs from other workspaces, see [How workspaces work](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#how-workspaces-work).
  </Accordion>

  <Accordion title="What’s the Claude Code workspace?">
    Anthropic creates the Claude Code workspace automatically the first time a member of your organization signs in to Claude Code with their Console account. It isolates Claude Code’s API keys, usage, and rate limits from your other workloads. See [Claude Code workspace](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#claude-code-workspace) for details.
  </Accordion>

  <Accordion title="Are there limits on workspaces?">
    Yes. Each organization can have up to 1,000 workspaces by default, and archived workspaces and the default workspace don’t count toward this limit. If you need more, contact your account team.
  </Accordion>

  <Accordion title="How do organization roles affect workspace access?">
    Organization admins automatically get the Workspace Admin role in all workspaces. Organization billing members automatically get the Workspace Billing role. Organization users and developers must be manually added to each workspace.
  </Accordion>

  <Accordion title="Which roles can be assigned in workspaces?">
    Organization users and developers can be assigned Workspace Admin, Workspace Developer, Workspace Limited Developer, or Workspace User roles. The Workspace Billing role cannot be manually assigned; it’s inherited from having the organization `billing` role.
  </Accordion>

  <Accordion title="Can organization admin or billing members’ workspace roles be changed?">
    Not while they hold those organization roles, with one exception: billing members can be upgraded to the Workspace Admin role. Organization admins and billing members also cannot be removed from workspaces while they hold those roles. To change their workspace access in any other way, change their organization role first.
  </Accordion>

  <Accordion title="What happens to workspace access when organization roles change?">
    If an organization admin or billing member is demoted to user or developer, they lose access to all workspaces except ones where they were manually assigned roles. When users are promoted to admin or billing roles, they gain automatic access to all workspaces.
  </Accordion>

  <Accordion title="What happens to API keys when a user is removed from a workspace?">
    Behavior depends on the [key type](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types).

    A personal or service account key stops working in a workspace shortly after its user or service account is removed from it. A service account key keeps working even if the user who created it is removed. Workspace keys (legacy keys without an owner) continue to work. In the [Claude Code workspace](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#claude-code-workspace), each key is bound to the member who created it and stops working when that member is removed.

    Personal keys are archived when their user is removed from the organization. If the user is re-invited, they need to create new keys; archived keys are not restored.
  </Accordion>
</AccordionGroup>

## See also

* [Admin API](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli)
* [Admin API reference](https://platform.claude.com/docs/en/api/organization?sdk_languages=cli)
* [Rate limits](https://platform.claude.com/docs/en/api/rate-limits?sdk_languages=cli)
* [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli) and the legacy [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api?sdk_languages=cli)
