---
title: Start building with Claude
url: https://platform.claude.com/docs/en/home
description: Build with Claude models through the Messages API or Claude Managed Agents.
---

<HomePage>
  # Start building with Claude

  Claude Platform gives you programmatic access to the same Claude models used in claude.ai and Claude Code.

  <HomeQuickChip primary icon="Play" href="https://platform.claude.com/docs/en/get-started?sdk_languages=cli">
    Quickstart
  </HomeQuickChip>

  <HomeQuickChip icon="CodeBrackets" href="https://platform.claude.com/docs/en/api/overview?sdk_languages=cli">
    API reference
  </HomeQuickChip>

  <HomePrompt icon="Agent" title="Automate work" short="Automate" project="/claude-api in this project, add an agent that triages our support queue nightly. Ask me what you need to know first." fresh="/claude-api build an agent that triages our support queue nightly. Start a new project for it." explain="Explain how I’d use the Claude API to build an agent that triages our support queue nightly" />

  <HomePrompt icon="Chat" title="Build chat tools" short="Chat" project="/claude-api in this project, add a support chatbot over our help-center docs. Ask me what you need to know first." fresh="/claude-api build a support chatbot over our help-center docs. Start a new project for it." explain="Explain how I’d use the Claude API to build a support chatbot over our help-center docs" />

  <HomePrompt icon="CodeBrackets" title="Extract data" short="Extract" project="/claude-api in this project, add a service that turns uploaded invoices into structured JSON. Ask me what you need to know first." fresh="/claude-api build a service that turns uploaded invoices into structured JSON. Start a new project for it." explain="Explain how I’d use the Claude API to build a service that turns uploaded invoices into structured JSON" />

  <HomePrompt icon="Edit" title="Generate content" short="Generate" project="/claude-api in this project, add a tool that generates on-brand email copy from briefs. Ask me what you need to know first." fresh="/claude-api build a tool that generates on-brand email copy from briefs. Start a new project for it." explain="Explain how I’d use the Claude API to build a tool that generates on-brand email copy from briefs" />

  ## Explore Claude models

  If you’re unsure which model to use, start with [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/overview?sdk_languages=cli) for most workloads. Use [Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/overview?sdk_languages=cli) for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.5 at higher effort still fall short. All current models support text and image input, text output, multilingual capabilities, vision, and tool use.

  * [Claude Fable 5.2](https://platform.claude.com/docs/en/models/fable-5-2/overview?sdk_languages=cli) (`claude-fable-5-2`) — Most capable — *For demanding reasoning and long-horizon agentic work* — $8 / input MTok, $40 / output MTok
  * [Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/overview?sdk_languages=cli) (`claude-opus-5-5`) — Complex projects — *For long-running agentic coding and knowledge work* — $4 / input MTok, $20 / output MTok
  * [Claude Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/overview?sdk_languages=cli) (`claude-sonnet-5-5`) — Everyday tasks — *The best combination of speed and intelligence* — $2 / input MTok, $10 / output MTok
  * [Claude Haiku 5.5](https://platform.claude.com/docs/en/models/haiku-5-5/overview?sdk_languages=cli) (`claude-haiku-5-5`) — Fastest — *For high-volume, latency-sensitive tasks* — From $0.10 / input MTok, From $0.50 / output MTok

  [Compare models](https://platform.claude.com/docs/en/models/overview?sdk_languages=cli)

  ## Choose how you build

  Run your own agent loop on the [Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages?sdk_languages=cli), or let [Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview?sdk_languages=cli) run the loop, tools, and sandbox for you.

  |  | Messages API | Claude Managed Agents |
  | ----- | ----- | ----- |
  | What it is | Direct access to Claude models | A prebuilt agent harness that runs on managed infrastructure |
  | Best for | Single-turn responses and low-level control | Complex, long-running agents |
  | Agent loop | You write the tool loop | Anthropic runs the tool loop and multiagent orchestration |
  | State | You manage the conversation history | Sessions keep history and files for you |
  | Sandbox | Bring your own | Linux container [hosted by Anthropic](https://platform.claude.com/docs/en/managed-agents/environments?sdk_languages=cli), or a [self-hosted sandbox](https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes?sdk_languages=cli) |

  [Messages API quickstart](https://platform.claude.com/docs/en/get-started?sdk_languages=cli), [Managed Agents quickstart](https://platform.claude.com/docs/en/managed-agents/quickstart?sdk_languages=cli)

  ## Install an SDK

  Anthropic offers [client SDKs](https://platform.claude.com/docs/en/cli-sdks-libraries/overview?sdk_languages=cli) in many popular languages, with built-in streaming, retries, and error handling.

  ### Python

  * [Python SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/python?sdk_languages=cli)
  * [PyPI](https://pypi.org/project/anthropic/)

  ```bash
  pip install anthropic
  ```

  ### TypeScript

  * [TypeScript SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/typescript?sdk_languages=cli)
  * [npm](https://www.npmjs.com/package/@anthropic-ai/sdk)

  ```bash
  npm install @anthropic-ai/sdk
  ```

  ### C\#

  * [C# SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/csharp?sdk_languages=cli)
  * [NuGet](https://www.nuget.org/packages/Anthropic)

  ```bash
  dotnet add package Anthropic
  ```

  ### Go

  * [Go SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/go?sdk_languages=cli)
  * [pkg.go.dev](https://pkg.go.dev/github.com/anthropics/anthropic-sdk-go/v2)

  ```bash
  go get github.com/anthropics/anthropic-sdk-go/v2
  ```

  ### Java

  * [Java SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/java?sdk_languages=cli)
  * [Maven Central](https://central.sonatype.com/artifact/com.anthropic/anthropic-java)

  ```kotlin
  implementation("com.anthropic:anthropic-java:3.18.0")
  ```

  ### PHP

  * [PHP SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/php?sdk_languages=cli)
  * [Packagist](https://packagist.org/packages/anthropic-ai/sdk)

  ```bash
  composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"
  ```

  ### Ruby

  * [Ruby SDK docs](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/ruby?sdk_languages=cli)
  * [RubyGems](https://rubygems.org/gems/anthropic)

  ```bash
  bundle add anthropic
  ```

  ### CLI

  * [CLI docs](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart?sdk_languages=cli)
  * [Releases](https://github.com/anthropics/anthropic-cli/releases)

  ```bash
  brew install anthropics/tap/ant
  ```

  ```bash CLI
  ant messages create \
    --model claude-opus-5-5 \
    --max-tokens 1024 \
    --message '{role: user, content: "Hello, Claude"}'
  ```

  ### cURL

  * [API reference](https://platform.claude.com/docs/en/api/overview?sdk_languages=cli)

  ## Explore features

  Connect Claude to your tools and data, and control how it responds. See the [features overview](https://platform.claude.com/docs/en/build-with-claude/overview?sdk_languages=cli) for the full list.

  <HomeFeatures>
    <HomeFeature title="Custom tools" href="https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools?sdk_languages=cli" art="custom-tools">
      Claude asks to call them; your code runs them and returns the result.
    </HomeFeature>

    <HomeFeature title="Structured outputs" href="https://platform.claude.com/docs/en/build-with-claude/structured-outputs?sdk_languages=cli" art="structured-outputs">
      Constrains Claude’s response to a JSON schema that you give, so the output is valid and parseable.
    </HomeFeature>

    <HomeFeature title="Effort" href="https://platform.claude.com/docs/en/build-with-claude/effort?sdk_languages=cli" art="effort">
      Controls how many tokens Claude spends on a response, trading thoroughness for token efficiency.
    </HomeFeature>

    <HomeFeature title="Vision" href="https://platform.claude.com/docs/en/build-with-claude/vision?sdk_languages=cli" art="vision">
      Claude can read and analyze images that you send to it.
    </HomeFeature>

    <HomeFeature title="MCP connector" href="https://platform.claude.com/docs/en/agents-and-tools/mcp-connector?sdk_languages=cli" art="mcp-connector">
      Connect Claude to remote MCP servers so it can call their tools, without running your own MCP client.
    </HomeFeature>

    <HomeFeature tile title="Streaming" href="https://platform.claude.com/docs/en/build-with-claude/streaming?sdk_languages=cli" art="streaming" />

    <HomeFeature tile title="Computer use" href="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool?sdk_languages=cli" art="computer-use" />

    <HomeFeature tile title="Fast mode" href="https://platform.claude.com/docs/en/build-with-claude/fast-mode?sdk_languages=cli" art="fast-mode" />

    <HomeFeature tile title="Prompt caching" href="https://platform.claude.com/docs/en/build-with-claude/prompt-caching?sdk_languages=cli" art="prompt-caching" />
  </HomeFeatures>

  ## Use Claude on your cloud

  Use Claude through the cloud account and billing you already have.

  * [Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock?sdk_languages=cli): Operated by AWS, inside the AWS security boundary.
  * [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws?sdk_languages=cli): Operated by Anthropic and billed through AWS Marketplace.
  * [Claude Models on Google Cloud](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview?sdk_languages=cli): Operated by Anthropic or Google and billed through Google Cloud.
  * [Microsoft Foundry](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry?sdk_languages=cli): Azure-native endpoints, billed through the Azure Marketplace.

  ## Get started

  1. **Make your first API call:** Set up your environment, install an SDK, and send your first message to Claude. [Go to the quickstart](https://platform.claude.com/docs/en/get-started?sdk_languages=cli)
  2. **Choose how to authenticate:** Pick a credential by where your code runs. On your own machine, sign in with the CLI. In CI or on a server with an identity provider, use Workload Identity Federation. Use a Developer API key where neither works, such as with a tool that needs a key. [Read the authentication guide](https://platform.claude.com/docs/en/manage-claude/authentication?sdk_languages=cli)
  3. **Understand the Messages API:** Learn the core request and response structure, including multi-turn conversations, system prompts, and stop reasons. [Read the Messages API guide](https://platform.claude.com/docs/en/build-with-claude/working-with-messages?sdk_languages=cli)
  4. **Choose the right model:** Compare Claude models by capability and cost to pick the best fit for your use case. [See the models overview](https://platform.claude.com/docs/en/models/overview?sdk_languages=cli)
  5. **Explore features and tools:** Discover what Claude can do: thinking, web search, file handling, structured outputs, and more. [Browse the features overview](https://platform.claude.com/docs/en/build-with-claude/overview?sdk_languages=cli)

  ## What’s new

  * December 4, 2026: [File checks for Inference hooks](https://platform.claude.com/docs/en/release-notes/overview?sdk_languages=cli#inference-hooks-file-checks) — File checks for Inference hooks are in beta for Claude Enterprise organizations.
  * December 3, 2026: [Terraform provider](https://platform.claude.com/docs/en/release-notes/overview?sdk_languages=cli#terraform-provider) — We’ve launched the Terraform provider in beta, so you can manage Claude Platform resources as code.
  * December 1, 2026: [Claude Managed Agents for Amazon Bedrock](https://platform.claude.com/docs/en/release-notes/overview?sdk_languages=cli#claude-managed-agents-for-amazon-bedrock) — We’ve launched Claude Managed Agents in beta on Amazon Bedrock.
  * November 30, 2026: [The new projects experience in the Claude Enterprise Analytics API](https://platform.claude.com/docs/en/release-notes/overview?sdk_languages=cli#analytics-api-new-projects-experience) — The Claude Enterprise Analytics API now reports daily usage of the new projects experience, in beta for Claude Enterprise organizations, at GET /v1/organizations/analytics/projects.
  * November 30, 2026: [Claude Sonnet 4.5 retirement](https://platform.claude.com/docs/en/release-notes/overview?sdk_languages=cli#claude-sonnet-4-5-retirement) — We’ve retired the Claude Sonnet 4.5 model (claude-sonnet-4-5-20250929 and claude-sonnet-4-5) on the Claude API.

  [Release notes](https://platform.claude.com/docs/en/release-notes/overview?sdk_languages=cli)

  ## Additional resources

  * [Claude Cookbook](https://platform.claude.com/cookbook): Code samples and patterns
  * [Starter apps](https://github.com/anthropics/claude-quickstarts): Deployable projects to build on
  * [Courses](https://academy.claude.com/courses): Interactive courses to master Claude
  * [Claude Code](https://code.claude.com/docs): An agentic coding assistant

  ## Next steps

  * [Quickstart](https://platform.claude.com/docs/en/get-started?sdk_languages=cli): Make your first API call to Claude.
  * [Features overview](https://platform.claude.com/docs/en/build-with-claude/overview?sdk_languages=cli): Explore Claude’s advanced features and capabilities.
  * [API reference](https://platform.claude.com/docs/en/api/overview?sdk_languages=cli): Look up endpoints, headers, and rate limits.
  * [Pricing](https://platform.claude.com/docs/en/about-claude/pricing?sdk_languages=cli): See prices for models and features.
</HomePage>
