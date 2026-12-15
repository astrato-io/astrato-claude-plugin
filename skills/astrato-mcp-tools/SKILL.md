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

Rules:

- Prefer read tools. Inspect before changing; re-read after changing.
- Use prepare then apply pairs as designed. Preview the prepared change to the user
   for anything beyond a trivial edit. Never bypass a prepare step.
- Never publish a semantic layer, change access, delete, unpublish or submit a support ticket
   unless the user asked for that specific action in this conversation. A draft or named
   version is not a publication; never report it as one.
- After a stale revision error, re-read and prepare the change again. Do not override it.
- Never request, repeat or store secrets. Connection secrets use the documented secure
   action flow, which the user completes.
- Bound queries (limits, date ranges) and report filters, parameters and observation time
   with results.
- If the Astrato MCP server is not connected or authorised, say so and ask the user to connect
   and sign in to it; do not substitute other data sources silently.
