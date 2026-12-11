---
name: generate
description: Find or generate Stolos company memos. Use when the user asks to generate a memo for a company.
---

Read and follow the [Stolos workflow](references/memo_prompt.en.md). Use the Stolos MCP tools named in the workflow.

Use the current date for `{{current_date}}`. Bind the company name, website, and LinkedIn page from the request to the corresponding inputs. Treat absent values as `none` and follow Step 0 to resolve them. This invocation starts the workflow described as `/stolos:generate`.
