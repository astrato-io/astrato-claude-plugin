---
name: astrato-mcp-tools
description: >-
  Map of the Astrato MCP tool families and their safety class (read, write, destructive,
  publish). Use before calling any astrato_* MCP tool, when choosing between tools, or when
  a request could change a semantic layer, dashboard, pinboard, access grant or connection.
---

# Astrato MCP tools and safety

Tool names are discovered live from the connected Astrato MCP server; this map is a guide to
families, not a schema. Never guess arguments: read the tool's own schema. Call
`astrato_get_context` first when identity or routing context is not already known.

| Family (prefix `astrato_`)   | Purpose                                                    | Class                                   |
| ---------------------------- | ---------------------------------------------------------- | --------------------------------------- |
| `get_context`                | Identity, tenant and design brief                          | read                                    |
| `semantic_layer_list`, `get`, `search`, `validate` | Inspect layers, datasets, fields, questions | read                                    |
| `data_prepare_query`, `data_execute_query`, `semantic_layer_execute_question` | Find query references; run governed or bounded queries | read (costs warehouse compute); the `debug` option also saves a private replay file, so pass it only when diagnosing a query |
| `semantic_layer_prepare_` and `apply_` tools | Two-step authoring: prepare previews, apply writes | write (draft only)                      |
| `semantic_layer_begin_edit_session`, `commit`, `rollback` | Draft edit sessions                | write                                   |
| `semantic_layer_create_version`, `publish` | Name a version, release a layer            | **publish**: needs explicit user intent |
| `data_prepare_` tools, `data_create_connection`, `data_apply_connection`, `data_import_csv` | Connections and imports | write; connection secrets are user-entered |
| `dashboard_`, `pinboard_`, `app_builder_` tools | Create and edit dashboards, pins, apps    | write; `delete` and `unpublish` destructive |
| `workspace_` collections    | Organise dashboards                                        | write; `delete_collection` destructive  |
| `management_access_`, `management_directory_` tools | Grants, users, groups                  | **access change**: needs explicit intent |
| `support_` tools                  | Tickets and weekly report                                  | `submit_ticket` sends externally        |

Rules:

1. Prefer read tools. Inspect before changing; re-read after changing.
2. Use `prepare_` then `apply_` pairs as designed. Preview the prepared change to the user
   for anything beyond a trivial edit. Never bypass a prepare step.
3. Never publish a semantic layer, change access, delete, unpublish or submit a support ticket
   unless the user asked for that specific action in this conversation. A draft or named
   version is not a publication; never report it as one.
4. After a stale-revision error, re-read and prepare the change again. Do not force it.
5. Never request, echo or store secrets. Connection secrets go through the documented
   secure-action flow (`data_get_secure_action_status`) that the user completes.
6. Bound queries (limits, date ranges) and report filters, parameters and observation time
   with results.
7. If the Astrato MCP server is not connected or authorised, say so and ask the user to connect
   and sign in to it; do not substitute other data sources silently.
