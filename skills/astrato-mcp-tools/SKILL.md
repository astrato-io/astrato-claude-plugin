---
name: astrato-mcp-tools
description: >-
  Map of the Astrato MCP tool families and their safety class (read, write, destructive,
  publish). Use before calling any Astrato MCP tool, when choosing between tools, or when
  a request could change a semantic layer, dashboard, pinboard, access grant or connection.
---

# Astrato MCP tools and safety

Tool names are discovered live from the connected Astrato MCP server; this map is a guide to
families, not a schema. Never guess arguments: read the tool's own schema. Call the context tool
first when identity or routing context is not already known. Every tool name starts with
astrato.

Tool families and their safety class:

- **Context**: identity, tenant and design brief. Read.
- **Semantic layer inspection, search and validation**: inspect layers, datasets, fields and
  questions. Read.
- **Data query and semantic layer question tools**: look up query references and answer
  governed or bounded queries. Read, but costs warehouse compute. Their diagnostic option also
  saves a private replay file, so turn it on only when diagnosing a query.
- **Semantic layer prepare and apply tools**: two-step authoring, where prepare previews and
  apply writes. Write (draft only).
- **Semantic layer edit sessions**: open, save or discard a draft. Write.
- **Semantic layer create version and publish**: name a version, release a layer.
  **Publish**: needs explicit user intent.
- **Data connection and CSV import tools**: connections and imports. Write; connection secrets are entered by the user.
- **Dashboard, pinboard and app builder tools**: create and edit dashboards, pins and apps.
  Write; delete and unpublish are destructive.
- **Workspace collection tools**: organise dashboards. Write; delete collection is destructive.
- **Management access and directory tools**: grants, users and groups. **Access change**: needs
  explicit intent.
- **Support tools**: tickets and the weekly report. Submit ticket sends externally.

Rules:

1. Prefer read tools. Inspect before changing; re-read after changing.
2. Use prepare then apply pairs as designed. Preview the prepared change to the user
   for anything beyond a trivial edit. Never bypass a prepare step.
3. Never publish a semantic layer, change access, delete, unpublish or submit a support ticket
   unless the user asked for that specific action in this conversation. A draft or named
   version is not a publication; never report it as one.
4. After a stale-revision error, re-read and prepare the change again. Do not override it.
5. Never request, repeat or store secrets. Connection secrets use the documented secure
   action flow, which the user completes.
6. Bound queries (limits, date ranges) and report filters, parameters and observation time
   with results.
7. If the Astrato MCP server is not connected or authorised, say so and ask the user to connect
   and sign in to it; do not substitute other data sources silently.
