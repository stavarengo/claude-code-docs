---
title: Admin API
url: https://platform.claude.com/docs/en/manage-claude/admin-api
description: Manage organization members, workspaces, invites, and API keys programmatically with the Admin API, using an Admin API key, an `org:admin` OAuth token, or a personal or service account key.
---

The [Admin API](https://platform.claude.com/docs/en/api/organization?sdk_languages=cli) lets you manage your organization’s members, workspaces, invites, and API keys programmatically instead of by hand in the [Claude Console](https://platform.claude.com/).

## Availability

The Admin API is available to Claude Console and Claude Enterprise organizations.

<Tip>
  The Admin API isn’t available to organizations on the claude.ai Team plan, and an individual Claude Console account can’t create an Admin API key.
</Tip>

If your company has a Claude Console organization, you can use the Admin API with that organization; see the [Admin API keys and tokens](https://platform.claude.com/docs/en/manage-claude/admin-api-keys?sdk_languages=cli) page. An individual Console account must first set up an organization on the [Organization settings](https://platform.claude.com/settings/organization) page (`platform.claude.com/settings/organization`) in the Claude Console.

Claude Enterprise (claude.ai) organizations call the Admin API with an Enterprise Admin API key created in claude.ai. From this page, only the members, invites, and [organization info](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#accessing-organization-info) endpoints apply to them. Outside this page, they can also call the following APIs and endpoints:

* The [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli), which is in beta and takes a key with the `read:analytics` scope.
* Enterprise-only endpoints: groups, custom-role reads, and the [Spend Limits API](https://platform.claude.com/docs/en/manage-claude/spend-limits-api?sdk_languages=cli).
* The [Plugins API](https://platform.claude.com/docs/en/manage-claude/plugins-api?sdk_languages=cli), the [Claude Tag API](https://platform.claude.com/docs/en/manage-claude/claude-tag-api?sdk_languages=cli), and the [Claude Code Managed Settings API](https://platform.claude.com/docs/en/api/beta/organization/claude_code/managed_settings?sdk_languages=cli), which are Enterprise-only and in beta.

For members, invites, groups, and custom roles, see [User management](https://platform.claude.com/docs/en/manage-claude/user-management?sdk_languages=cli).

[Cloud platforms](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#cloud-platforms) lists the endpoints you can call on Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS.

## Authentication

The Admin API accepts any of these three credentials:

* A **Console Admin API key** (starting with `sk-ant-admin...`) sent in the `x-api-key` header or the `authorization: Bearer` header. Only organization members with the admin role can provision one. See [Admin API keys and tokens](https://platform.claude.com/docs/en/manage-claude/admin-api-keys?sdk_languages=cli).
* An **OAuth bearer token** with the `org:admin` scope, sent in the `authorization: Bearer` header. A user needs the admin role to obtain one. See [OAuth bearer token](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#oauth-bearer-token). For the role a service account needs, see [Permission boundaries](https://platform.claude.com/docs/en/manage-claude/wif-reference?sdk_languages=cli#permission-boundaries) on the Workload Identity Federation (WIF) reference page.
* A **personal key** or **service account key** scoped to the organization, sent in the `x-api-key` header or the `authorization: Bearer` header. The key has the permissions of its linked account. See [Key types](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types) on the Developer API keys page.

An Admin API key covers most endpoints, but the service-account, federation-issuer, and federation-rule endpoints accept only an `org:admin` OAuth token. The following examples call the [organization info endpoint](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#accessing-organization-info) with an OAuth token and with an Admin API key.

The SDK exposes the endpoints on this page under `client.organization`, and the `ant` CLI under `ant organization`. The examples on this page use the default client, which reads an Admin API key from `ANTHROPIC_API_KEY` or an OAuth bearer token from `ANTHROPIC_AUTH_TOKEN`. The comments in each list example say whether it fetches more pages or reads only the first. For each endpoint’s parameters and responses, see the [Admin API reference](https://platform.claude.com/docs/en/api/organization?sdk_languages=cli).

### OAuth bearer token

You need the latest version of the `ant` CLI. To install it, see [Installation](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart?sdk_languages=cli#installation) in the CLI quickstart.

Unlike a usual sign-in, which works in one workspace, an admin sign-in can make changes across your organization.

The following commands change environment variables, so run them in a shell that you keep for administration. They list your profiles, unset `ANTHROPIC_API_KEY`, sign in under a separate profile with the `org:admin` scope, and export the token. The `--admin` flag in the `ant auth login` command adds the `org:admin` scope to the scopes that a sign-in already requests.

The sign-in also makes the `admin` profile the CLI’s active profile. Your other shells use it too. Until you switch back, clients in those shells that use the active profile, such as the `ant` CLI, can run as an admin.

```bash CLI
# List your profiles. An asterisk marks the active one.
# Note it, so that you can switch back later:
ant profile list

# Unset the API key variable.
# While that variable is set, the SDK and the CLI use the key and not the token:
unset ANTHROPIC_API_KEY

ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```

In this shell, the SDK and the `ant` CLI send the exported token on every call, whichever profile is active.

For organization webhooks, sign in another way, as the [Sign in for organization webhooks](https://platform.claude.com/docs/en/manage-claude/admin-api-keys?sdk_languages=cli#sign-in-for-organization-webhooks) section describes.

Call the Admin API with the exported token:

<CodeGroup>
  ```bash CLI
  ant organization retrieve
  ```
</CodeGroup>

The token in `ANTHROPIC_AUTH_TOKEN` is short-lived, and nothing renews it there. When requests start to return 401, follow these steps:

1. Rerun the `export` command, which gets a new token if the old one has expired.
2. If requests still return 401, sign in again with the same `ant auth login` command that you used, and rerun the `export` command.

When you finish your admin work, undo what the sign-in commands changed. What to run for the active profile depends on whether you have a profile other than the one you signed in under:

* **You have another profile:** Switch back to the profile that was active before you signed in. If it was `default`, run `ant profile activate default`.
* **You have no other profile:** `ant auth logout --all` revokes the tokens on the server and removes every profile and credential. Run it so that the profile you signed in under doesn’t stay the active one.

If you switched back, the profile you signed in under keeps its credential on disk. If you won’t need that credential for your next admin session, run `ant auth logout --profile` with the profile’s name, such as `admin`. That revokes its tokens on the server and deletes the credential.

The `unset` and `export` commands changed environment variables only in the shell where you ran them. To undo them, do one of these:

* Close that shell.
* To keep using the shell, unset `ANTHROPIC_AUTH_TOKEN`, and set `ANTHROPIC_API_KEY` again if you use it.

For CI and other non-interactive workloads, mint the token with Workload Identity Federation instead of logging in interactively. See [Manage WIF with the Admin API](https://platform.claude.com/docs/en/manage-claude/wif-admin-api?sdk_languages=cli#workload-ci-and-automation).

### Admin API key

To create an Admin API key for your organization type, see [Admin API keys and tokens](https://platform.claude.com/docs/en/manage-claude/admin-api-keys?sdk_languages=cli).

<CodeGroup>
  ```bash CLI
  ant organization retrieve
  ```
</CodeGroup>

## How the Admin API works

Authenticate with any credential from [Authentication](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#authentication), then manage the following resources:

* Organization members and their roles
* Organization invites
* Workspaces and their members
* API keys
* Service accounts, federation issuers, and federation rules (`org:admin` OAuth token only)

Common uses include automating onboarding and offboarding, managing workspace access, and auditing API keys.

## Organization roles and permissions

Claude Console organizations have five organization-level roles. For details, see [API Console roles and permissions](https://support.claude.com/en/articles/10186004-api-console-roles-and-permissions).

| Role | Permissions |
| ----- | ----- |
| user | Can use playground |
| claude\_code\_user | Can use playground and [Claude Code](https://code.claude.com/docs/en/overview) |
| developer | Can use playground and manage API keys |
| billing | Can use playground and manage billing details |
| admin | Can do all of the preceding, plus manage users |

Claude Enterprise organizations have a different set of roles, including owners and a primary owner. See [Organization roles](https://platform.claude.com/docs/en/manage-claude/user-management?sdk_languages=cli#organization-roles).

## Key concepts

### Organization members

List [organization members](https://platform.claude.com/docs/en/api/organization/users/retrieve?sdk_languages=cli), update their roles, and remove them.

List the members of your organization:

<CodeGroup>
  ```bash CLI
  # At a terminal, the view fetches more pages as you scroll. When piped or with `--format json`, `--limit` caps the results.
  ant organization:users list --limit 10
  ```
</CodeGroup>

Update a member’s role:

<CodeGroup>
  ```bash CLI
  ant organization:users update \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --role developer
  ```
</CodeGroup>

Remove a member from the organization:

<CodeGroup>
  ```bash CLI
  ant organization:users remove --user-id user_01WxYzAbCdEfGhJkMnPqRsTu
  ```
</CodeGroup>

### Organization invites

Invite users to your organization and manage pending [invites](https://platform.claude.com/docs/en/api/organization/invites/retrieve?sdk_languages=cli).

Invite a user to your organization:

<CodeGroup>
  ```bash CLI
  ant organization:invites create --email user@example.com --role developer
  ```
</CodeGroup>

List pending, accepted, and expired invites:

<CodeGroup>
  ```bash CLI
  # At a terminal, the view fetches more pages as you scroll. When piped or with `--format json`, `--limit` caps the results.
  ant organization:invites list --limit 10
  ```
</CodeGroup>

Delete an invite:

<CodeGroup>
  ```bash CLI
  ant organization:invites delete --invite-id invite_015gWxHNr6h6TdRPZTmuCGnn
  ```
</CodeGroup>

### Workspaces

See [Workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli) for Console and API examples.

### Workspace members

Manage [user access to specific workspaces](https://platform.claude.com/docs/en/api/organization/workspaces/members/retrieve?sdk_languages=cli).

Add a member to a workspace:

<CodeGroup>
  ```bash CLI
  ant organization:workspaces:members add \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --user-id user_01WxYzAbCdEfGhJkMnPqRsTu \
    --workspace-role workspace_developer
  ```
</CodeGroup>

List the members of a workspace:

<CodeGroup>
  ```bash CLI
  # At a terminal, the view fetches more pages as you scroll. When piped or with `--format json`, `--limit` caps the results.
  ant organization:workspaces:members list \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ \
    --limit 10
  ```
</CodeGroup>

Update a workspace member’s role:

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

### API keys

Monitor and manage [API keys](https://platform.claude.com/docs/en/api/organization/api_keys/list?sdk_languages=cli). Each key in the response includes these fields:

* `expires_at`: when the key expires. It’s `null` for a key without an expiration (see [Key expiration](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-expiration)).
* `principal`: the identity the key acts as (see [Key types](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types)). It’s `{"type": "user_actor", "user_id": "user_..."}` for a personal key, `{"type": "service_account_actor", "service_account_id": "svac_..."}` for a service account key, and `null` for a workspace key.
* `scope`: where the key can work. It’s `{"type": "workspace", "workspace_id": "wrkspc_..."}` for a key scoped to one workspace, and `{"type": "organization"}` for a key scoped to the organization, which can work in several workspaces.

Filtering the list by `workspace_id` with the default workspace’s ID returns only keys scoped to the default workspace. A key scoped to the organization isn’t returned under any `workspace_id` filter. To list such keys, leave out `workspace_id`: the list then includes every Developer API key that your credential can list (see [Developer API keys](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli)).

List the active API keys in a workspace:

<CodeGroup>
  ```bash CLI
  # At a terminal, the view fetches more pages as you scroll. When piped or with `--format json`, `--limit` caps the results.
  ant organization:api-keys list \
    --limit 10 \
    --status active \
    --workspace-id wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ
  ```
</CodeGroup>

Rename or deactivate an API key:

<CodeGroup>
  ```bash CLI
  ant organization:api-keys update \
    --api-key-id apikey_01Rj2N8SVvo6BePZj99NhmiT \
    --status inactive \
    --name "New Key Name"
  ```
</CodeGroup>

### Service accounts

Create and manage service accounts (`svac_...`), the non-human identities that [service account keys](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types) and [Workload Identity Federation](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation?sdk_languages=cli) tokens act as. These endpoints, like the federation-issuer and federation-rule endpoints, require an `org:admin` OAuth token. See [Service accounts in Manage WIF with the Admin API](https://platform.claude.com/docs/en/manage-claude/wif-admin-api?sdk_languages=cli#service-accounts).

### Federation issuers

Register the OIDC identity providers (`fdis_...`) whose tokens may assert workload identity for your organization. See [Federation issuers in Manage WIF with the Admin API](https://platform.claude.com/docs/en/manage-claude/wif-admin-api?sdk_languages=cli#federation-issuers).

### Federation rules

Manage the rules (`fdrl_...`) that map issuer tokens to service accounts and scopes. See [Federation rules in Manage WIF with the Admin API](https://platform.claude.com/docs/en/manage-claude/wif-admin-api?sdk_languages=cli#federation-rules).

## Accessing organization info

The `/v1/organizations/me` endpoint returns the organization that your credential belongs to:

<CodeGroup>
  ```bash CLI
  ant organization retrieve
  ```
</CodeGroup>

```json
{
  "id": "12345678-1234-5678-1234-567812345678",
  "type": "organization",
  "name": "Organization Name"
}
```

For parameter details and response schemas, see the [Organization Info API reference](https://platform.claude.com/docs/en/api/organization/retrieve?sdk_languages=cli).

## Usage and cost reports

Track your organization’s usage and costs with the [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli). The [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api?sdk_languages=cli) is the legacy API for this data.

## Claude Code analytics

Monitor developer productivity and Claude Code adoption with the [Claude Code Analytics API](https://platform.claude.com/docs/en/manage-claude/claude-code-analytics-api?sdk_languages=cli).

## Rate limits

Read the rate limits configured for your organization and its workspaces, and set workspace rate limits, with the [Rate Limits API](https://platform.claude.com/docs/en/manage-claude/rate-limits-api?sdk_languages=cli).

## Compliance API

Retrieve audit and activity data for your organization with the [Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api?sdk_languages=cli). Admin API keys can read only the Activity Feed. The exception is the [Safety Cases API](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/safety-cases-api?sdk_languages=cli#get-access): an Admin API key that you create while that API is available to your organization also reaches it. Through that API, the key can read flagged messages and respond to Safety Cases. For full access, see [Set up the Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api-access?sdk_languages=cli).

## Organization webhooks

Register webhook endpoints for events about enforcement actions on your organization’s user profiles with [organization webhooks](https://platform.claude.com/docs/en/manage-claude/organization-webhooks?sdk_languages=cli).

## Cloud platforms

On the following cloud platforms, send requests to the platform’s base URL. Use the platform’s credentials instead of the ones under [Authentication](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#authentication).

On [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws?sdk_languages=cli), only these Admin API endpoints are available:

* The workspace endpoints: create, get, list, update, and archive on `/v1/organizations/workspaces`.
* The external key endpoints, for [customer-managed encryption keys (CMEK)](https://platform.claude.com/docs/en/manage-claude/cmek-claude-platform-on-aws?sdk_languages=cli): register, get, list, update, and delete on `/v1/organizations/external_keys`. Attaching a key to a workspace validates it.
* The [telemetry destination endpoints](https://platform.claude.com/docs/en/api/claude-platform-on-aws-iam-actions?sdk_languages=cli#telemetry-destinations).
* The compliance settings endpoints, to read and change the [Compliance API](https://platform.claude.com/docs/en/manage-claude/compliance-api?sdk_languages=cli) setting: get and update on `/v1/organizations/compliance_settings`.
* The [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli) endpoints, which are in beta: `/v1/organizations/analytics/usage` and `/v1/organizations/analytics/cost`.

For the base URL and credentials, see [Making requests on Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws?sdk_languages=cli#making-requests).

On [Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed?sdk_languages=cli), use the organization-level base URL that [Making requests on Claude Models on Google Cloud (Anthropic managed)](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed?sdk_languages=cli#making-requests) describes. You can call these Admin API endpoints:

* The workspace endpoints: create, get, list, update, and archive on `/v1/organizations/workspaces`.
* The [external key endpoints](https://platform.claude.com/docs/en/api/claude-models-on-google-cloud-anthropic-managed-iam-permissions?sdk_languages=cli#encryption-keys), for CMEK: create, get, list, update, and delete on `/v1/organizations/external_keys`. To verify and attach a key, follow [Set up CMEK with Google Cloud KMS](https://platform.claude.com/docs/en/manage-claude/cmek-google-cloud-kms?sdk_languages=cli#register-the-key-with-anthropic).
* The [Usage and Cost Analytics API](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api?sdk_languages=cli) endpoints, which are in beta: `/v1/organizations/analytics/usage` and `/v1/organizations/analytics/cost`.
* The usage endpoint of the legacy [Usage and Cost API](https://platform.claude.com/docs/en/manage-claude/usage-cost-api?sdk_languages=cli): `/v1/organizations/usage_report/messages`.
* The [Rate Limits API](https://platform.claude.com/docs/en/manage-claude/rate-limits-api?sdk_languages=cli) endpoints that read limits: `GET /v1/organizations/rate_limits` and `GET /v1/organizations/workspaces/{workspace_id}/rate_limits`.

## Best practices

* Use meaningful names and descriptions for workspaces and API keys
* Handle errors from failed operations
* Regularly audit member roles and permissions
* Archive unused workspaces and delete pending invites you no longer need
* Monitor API key usage, audit each key’s `expires_at` (see [Key expiration](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-expiration)), and rotate keys periodically

## FAQ

<AccordionGroup>
  <Accordion title="What permissions are needed to use the Admin API?">
    In a Claude Console organization, you need the admin organization role to create a Console Admin API key or to sign in with the `org:admin` scope. For every credential the Admin API accepts and how roles apply to each one, see the [Authentication](https://platform.claude.com/docs/en/manage-claude/admin-api?sdk_languages=cli#authentication) section. A Claude Enterprise organization uses an Enterprise Admin API key instead. See the [Admin API keys and tokens](https://platform.claude.com/docs/en/manage-claude/admin-api-keys?sdk_languages=cli) page.
  </Accordion>

  <Accordion title="Can the Admin API create API keys?">
    No. You create API keys in the Claude Console. The Admin API can only read, rename, and change the status of existing keys.
  </Accordion>

  <Accordion title="What happens to API keys when removing a user?">
    Behavior depends on the [key type](https://platform.claude.com/docs/en/manage-claude/api-keys?sdk_languages=cli#key-types).

    Personal keys stop working when their user is removed from the organization. Service account keys stop working if their service account is archived, but continue to work even if the user that created them is removed. Workspace API keys continue to work. In the [Claude Code workspace](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#claude-code-workspace), each key is bound to the member who created it and stops working when that member is removed.
  </Accordion>

  <Accordion title="Can organization admins be removed through the API?">
    No. The API can’t remove members with the admin role.
  </Accordion>

  <Accordion title="How long do organization invites last?">
    Invites expire after 21 days. The expiration period isn’t configurable.
  </Accordion>
</AccordionGroup>

For workspace-specific questions, see the [Workspaces FAQ](https://platform.claude.com/docs/en/manage-claude/workspaces?sdk_languages=cli#faq).
