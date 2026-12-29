---
catalog_title: IVUS
catalog_description: Map compliance controls, redact identifiers, and analyze cloud workloads
catalog_icon: /integrations/assets/ivus.png
catalog_tags: ["mcp", "connectors"]
---

# IVUS MCP tool for ADK

<div class="language-support-tag">
  <span class="lst-supported">Supported in ADK</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span>
</div>

The [IVUS Governance MCP Server](https://mcp.ivus.app/mcp/app) connects your ADK
agent to [IVUS](https://ivus.app/) via Streamable HTTP (MCP `2025-03-26`). It
exposes compliance control mapping, in-memory identifier redaction, specialist
governance role catalogs, and authenticated AI workload reviews for regulated
cloud deployments.

## Use cases

- **Compliance Control Mapping**: Generate advisory checklists referencing HIPAA
  §164.312, SDAIA NDI v1.1 & OE v5.0, Saudi PDPL, NCA ECC, ISO/IEC 27001:2022,
  and CSA CCM v4.1.1 for cloud, API, healthcare, and public-sector workloads.

- **In-Memory Sensitive Data Redaction**: Run best-effort regex redaction across
  sample MRNs, SSNs, labeled National IDs/Iqamas, card-like digit sequences, and
  API tokens in memory without persisting the input (`stored: false`).

- **Authenticated Governance Reviews & Notes**: Analyze de-identified workload
  architectures with specialist governance roles and persist review notes scoped
  to your OAuth 2.1 account.

## Prerequisites

- **No authentication required** for read-only discovery, compliance control
  mapping, and in-memory redaction (`list_specialist_agents`,
  `map_compliance_controls`, `redact_sensitive_identifiers`).
- **Optional OAuth 2.1 Bearer token** from [IVUS](https://ivus.app/) for live
  AI specialist analysis and persistent workspace notes
  (`analyze_workload_with_ai`, `search_workspace_compliance_notes`,
  `save_compliance_review_note`).

## Use with agent

=== "Python"

    === "Remote MCP Server"

        ```python
        import os

        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset
        from google.adk.tools.mcp_tool.mcp_session_manager import (
            StreamableHTTPConnectionParams,
        )

        # Optional: set IVUS_ACCESS_TOKEN for authenticated analysis & notes tools
        ivus_token = os.environ.get("IVUS_ACCESS_TOKEN", "")
        headers = {"Authorization": f"Bearer {ivus_token}"} if ivus_token else {}

        root_agent = Agent(
            model="gemini-flash-latest",
            name="ivus_governance_agent",
            instruction=(
                "Help users map cloud compliance controls, redact sensitive "
                "identifiers in memory, and review governance checklists using IVUS."
            ),
            tools=[
                McpToolset(
                    connection_params=StreamableHTTPConnectionParams(
                        url="https://mcp.ivus.app/mcp",
                        headers=headers,
                    ),
                )
            ],
        )
        ```

=== "TypeScript"

    === "Remote MCP Server"

        ```typescript
        import { LlmAgent, MCPToolset } from "@google/adk";

        // Optional: set IVUS_ACCESS_TOKEN for authenticated analysis & notes tools
        const ivusToken = process.env.IVUS_ACCESS_TOKEN ?? "";
        const headers: Record<string, string> = ivusToken
            ? { Authorization: `Bearer ${ivusToken}` }
            : {};

        const rootAgent = new LlmAgent({
            model: "gemini-flash-latest",
            name: "ivus_governance_agent",
            instruction:
                "Help users map cloud compliance controls, redact sensitive " +
                "identifiers in memory, and review governance checklists using IVUS.",
            tools: [
                new MCPToolset({
                    type: "StreamableHTTPConnectionParams",
                    url: "https://mcp.ivus.app/mcp",
                    transportOptions: {
                        requestInit: { headers },
                    },
                }),
            ],
        });

        export { rootAgent };
        ```

## Available tools

Tool | Auth | Description
---- | ---- | -----------
`list_specialist_agents` | None | Return descriptions for 6 IVUS specialist governance roles and Policy v1.0 framework references
`map_compliance_controls` | None | Generate rule-based advisory control checklists for cloud, API, healthcare, or sovereign workloads
`redact_sensitive_identifiers` | None | Apply best-effort in-memory regex redaction to MRNs, SSNs, National IDs/Iqamas, card numbers, and tokens without storing input
`analyze_workload_with_ai` | OAuth 2.1 | Run live AI specialist governance analysis on a de-identified workload description
`search_workspace_compliance_notes` | OAuth 2.1 | Search compliance review notes scoped to the authenticated OAuth 2.1 account
`save_compliance_review_note` | OAuth 2.1 | Save a redacted compliance review note scoped to the authenticated OAuth 2.1 account

## Additional resources

- [IVUS Platform](https://ivus.app/)
- [IVUS Tools & Integrations Catalog](https://ivus.app/integrations)
- [IVUS MCP Interactive App Preview](https://mcp.ivus.app/mcp/app)
- [IVUS MCP Discovery Endpoint](https://mcp.ivus.app/mcp)
- [IVUS Compliance Manifest (JSON)](https://ivus.app/.well-known/compliance.json)
- [IVUS Privacy Policy](https://ivus.app/privacy)
