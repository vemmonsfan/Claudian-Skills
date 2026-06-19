---
name: n8n-official
description: Official n8n Instance MCP skill for building workflows via natural language. Use when the user wants to create, build, design, or modify n8n workflows, automate a process, connect services, set up triggers/actions, or do anything with n8n. Triggers on: 写工作流, 创建n8n, 搭建自动化, 用n8n, n8n工作流, 构建workflow, 帮我做n8n, create workflow, build n8n, n8n automation, workflow builder, or any expression of intent to work with n8n. This skill routes all n8n workflow-building tasks through the official Instance MCP tools (server name: n8n-mcp) using the 8-step Workflow Builder process. Do NOT use this skill for tasks unrelated to n8n workflow construction.
---

# n8n Official MCP — Workflow Builder

This skill enables AI-assisted n8n workflow construction using the **official n8n Instance MCP** tools (24 tools via Streamable HTTP). The MCP server is configured as `n8n-mcp` in `.mcp.json`.

## When Activated

You have been activated because the user wants to do something with n8n. **Do not ask the user to clarify whether to use the official MCP** — just use it. All n8n workflow tasks route through the tools below.

## Tool Categories at a Glance

| Category | Tools | Purpose |
|----------|-------|---------|
| **SDK & Discovery** | `get_sdk_reference` `get_suggested_nodes` `search_nodes` `get_node_types` | Learn SDK patterns, find nodes, get type definitions |
| **Build & Validate** | `validate_workflow` `create_workflow_from_code` `update_workflow` | Write, validate, create, and modify workflows |
| **Workflow Management** | `search_workflows` `get_workflow_details` `publish_workflow` `unpublish_workflow` `archive_workflow` | Manage existing workflows |
| **Execution & Testing** | `execute_workflow` `test_workflow` `prepare_test_pin_data` `get_execution` `search_executions` | Run, test, and monitor workflows |
| **Credentials** | `list_credentials` | Find credential IDs for node configuration |
| **Data Tables** | `search_data_tables` `create_data_table` `rename_data_table` `add_data_table_column` `delete_data_table_column` `rename_data_table_column` `add_data_table_rows` | Manage structured data tables |
| **Projects & Folders** | `search_projects` `search_folders` | Organize workflows |

## Standard 8-Step Workflow Builder Process

Follow these steps **in order** when building a new workflow. Do not skip steps.

```
Step 1: get_sdk_reference
  → Read the SDK reference FIRST. Never guess SDK syntax.
  → Also call with sections "guidelines" and "design" for coding rules.

Step 2: get_suggested_nodes
  → Call with ALL relevant categories for the user's task.
  → Categories: chatbot, notification, scheduling, data_transformation,
    data_persistence, data_extraction, document_processing, form_input,
    content_generation, triage, scraping_and_research
  → Use the recommendations and pattern hints to plan the workflow.

Step 3: search_nodes
  → Search for each service/trigger/utility node you plan to use.
  → Example: queries=["slack", "schedule trigger", "set", "if", "code"]
  → Note the discriminators (resource/operation/mode) in results.

Step 4: get_node_types
  → Call with ALL node IDs you plan to use, including discriminators.
  → Example: nodeIds=["n8n-nodes-base.slack", {nodeId:"n8n-nodes-base.httpRequest",resource:"request",operation:"send"}]
  → Returns exact TypeScript parameter names. DO NOT guess names.

Step 5: Write & Validate
  → Write the workflow code using SDK patterns from Step 1 and parameter
    names from Step 4.
  → Call validate_workflow(code) with your full code.
  → Fix errors and re-validate until valid. This may take 2-3 cycles.
  → Include a short `description` (1-2 sentences) when creating.

Step 6: create_workflow_from_code
  → Call with the validated code + name + description.
  → Returns workflow ID, URL, and auto-assigned credentials.

Step 7: Test (Optional but Recommended)
  → Call prepare_test_pin_data(workflowId) to get pin data schemas.
  → Generate realistic sample data matching the schemas.
  → Call test_workflow(workflowId, pinData) to simulate execution.
  → Use get_execution(workflowId, executionId) to check results.

Step 8: publish_workflow
  → Call publish_workflow(workflowId) to activate for production.
```

## Quick Reference: All 24 Tools

### SDK & Discovery
- `get_sdk_reference(section?)` — **ALWAYS CALL FIRST**. Returns Workflow SDK patterns, expressions, functions, and coding guidelines. Use `section` for targeted lookup: "patterns", "expressions", "functions", "rules", "import", "guidelines", "design", or omit for full reference.
- `get_suggested_nodes(categories[])` — Returns curated node recommendations with pattern hints. Categories: chatbot, notification, scheduling, data_transformation, data_persistence, data_extraction, document_processing, form_input, content_generation, triage, scraping_and_research.
- `search_nodes(queries[])` — Search by service name, trigger type, or utility. Returns node IDs and discriminators.
- `get_node_types(nodeIds[])` — Returns TypeScript parameter definitions. Accepts plain strings or objects with `{nodeId, version?, resource?, operation?, mode?}`.

### Build & Validate
- `validate_workflow(code)` — Validate SDK code before creating/updating. Returns `{valid, errors[], warnings[], hint?}`.
- `create_workflow_from_code(code, name?, description?, projectId?, folderId?)` — Create a workflow from validated code. Returns `{workflowId, name, nodeCount, url, autoAssignedCredentials}`.
- `update_workflow(workflowId, operations[])` — Atomic batch update. Supports: addNode, removeNode, updateNodeParameters, setNodeParameter, renameNode, addConnection, removeConnection, setNodeCredential, setNodePosition, setNodeDisabled, setWorkflowMetadata. Max 100 ops per call.

### Workflow Management
- `search_workflows(query?, projectId?, limit?)` — Search existing workflows.
- `get_workflow_details(workflowId)` — Get full details including triggers, nodes, and connections.
- `publish_workflow(workflowId)` — Activate for production.
- `unpublish_workflow(workflowId)` — Deactivate.
- `archive_workflow(workflowId)` — Archive (soft delete).

### Execution & Testing
- `execute_workflow(workflowId, executionMode?, inputs?)` — Execute with "manual" or "production" mode. Inputs support chat, form, and webhook types.
- `test_workflow(workflowId, pinData, triggerNodeName?)` — Test with simulated pin data. Logic nodes (Set, If, Code) execute normally; trigger/credential/HTTP nodes use pin data.
- `prepare_test_pin_data(workflowId)` — Generate pin data schemas for nodes that need simulation. Returns `{nodeSchemasToGenerate, nodesWithoutSchema, nodesSkipped, coverage}`.
- `get_execution(workflowId, executionId, includeData?, nodeNames?, truncateData?)` — Get execution results. Set `includeData: true` for node-level outputs.
- `search_executions(workflowId?, status?, startedAfter?, startedBefore?, limit?)` — Search execution history.

### Credentials
- `list_credentials(query?, type?, projectId?, limit?)` — List available credentials. Use to find credential IDs for `setNodeCredential`.

### Data Tables
- `search_data_tables(query?, projectId?, limit?)` — Find existing data tables.
- `create_data_table(projectId, name, columns[])` — Create with typed columns (string, number, boolean, date).
- `rename_data_table(dataTableId, projectId, name)` — Rename.
- `add_data_table_column(dataTableId, projectId, name, type)` — Add a column.
- `delete_data_table_column(dataTableId, projectId, columnId)` — Delete a column (destructive).
- `rename_data_table_column(dataTableId, projectId, columnId, name)` — Rename a column.
- `add_data_table_rows(dataTableId, projectId, rows[])` — Insert rows (max 1000/call).

### Projects & Folders
- `search_projects(query?, type?, limit?)` — Find projects. type: "personal" or "team".
- `search_folders(projectId, query?, limit?)` — Find folders within a project.

## What Official MCP CANNOT Do

The following community `n8n-mcp` features are NOT available in the official MCP:

| Missing Feature | Workaround |
|----------------|-----------|
| `n8n_generate_workflow` (NL → workflow) | Use the 8-step process above. `get_suggested_nodes` + `get_node_types` + Claude writing SDK code achieves the same result with more control. |
| `n8n_deploy_template` (template library) | Use `get_suggested_nodes` for pattern-based recommendations (covers 11 workflow categories). If a specific n8n.io template is needed, the user can open https://n8n.io/workflows and describe the structure — then implement with official tools. |
| `n8n_autofix_workflow` | Manual fix + re-validate loop. The `validate_workflow` response includes actionable `hint` fields for recovery. |

## Key Principles

1. **SDK First**: Never guess workflow code syntax. Always call `get_sdk_reference` before writing.
2. **Types Before Code**: Always call `get_node_types` for every node you plan to use. Guessing parameter names creates invalid workflows.
3. **Validate Then Create**: Always `validate_workflow` before `create_workflow_from_code`.
4. **Iterate**: Validation → fix → re-validate is normal (2-3 cycles expected).
5. **Test Before Publish**: Use `prepare_test_pin_data` + `test_workflow` to verify before activating.
6. **Update Atomically**: Use `update_workflow` with batch operations — the whole batch succeeds or fails together.
7. **Credentials are Separate**: Use `list_credentials` to find IDs, then `setNodeCredential` to attach them. Never hardcode secrets in workflow code.

## Common Patterns

### Creating a Webhook Workflow
```
get_sdk_reference → get_suggested_nodes(["form_input","notification"])
→ search_nodes(["webhook","slack"])
→ get_node_types(["n8n-nodes-base.webhook","n8n-nodes-base.slack"])
→ write code → validate_workflow → create_workflow_from_code
→ test_workflow → publish_workflow
```

### Creating a Scheduled Workflow
```
get_sdk_reference → get_suggested_nodes(["scheduling","data_transformation"])
→ search_nodes(["schedule trigger","http request","set"])
→ get_node_types([...]) → write code → validate → create → test → publish
```

### Modifying an Existing Workflow
```
search_workflows → get_workflow_details → [plan changes]
→ update_workflow(operations: [addNode/updateNodeParameters/addConnection/etc])
→ validate_workflow (on updated code) → test_workflow
```

### Querying & Monitoring
```
search_workflows → get_workflow_details → execute_workflow
→ search_executions → get_execution(includeData: true)
```
