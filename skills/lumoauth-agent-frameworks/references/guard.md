# LumoAuth Guard in framework code

Rules for code that uses LumoAuth Guard (`lumoauth.guard`, `@lumoauth/agent/guard`). The set-up steps are in `SKILL.md`.

## Rules to follow in the code

- **Tiers.** Every tool is `read`, `write`, `execute`, `external`, `destructive` or `admin`, read from its name, then its description; an unknown tool is `execute`. Label the tools that matter: `guard_tools(tools, labels={"create_refund": {"risk": "external", "capability": "refunds:create"}})`.
- **Grants.** The agent's capabilities in LumoAuth decide. `tier:read` allows every reading tool of the user's own, `tool:send_email` allows one tool, and `mcp:<server>:<risk>:<tool>` allows an MCP tool. The user changes them on the agent's page.
- **Refusals.** Each adapter gives the refusal to the model as the tool result. Do not catch a `GuardError` to run the tool anyway, and do not retry a refused call with other arguments.
- **Approvals.** The default asks in the terminal on a developer machine. For a deployed agent set `approvals` to `lumoauth` (the agent's owner answers in the portal or the LumoAuth app) or pass an approval function. With `interrupts=True` (LangGraph, OpenAI Agents SDK, Pydantic AI, Google ADK, LlamaIndex, Vercel AI SDK, Mastra hooks) the run pauses in the framework's own way; resume with `approve(request)` or `deny(request)`, never with a plain `True` in LangGraph or Mastra.
- **Runs.** Where the framework gives no run id (plain functions, Vercel AI SDK, LangGraph without `run_id`), put `with guard.run():` or `guard.run(() => ...)` around one agent run, so that the budget counts per run.

- **Tool names.** A tool name and an MCP server name hold at most 80 bytes of UTF-8 and none of `/`, `:`, `#`, `*`. The Guard blocks a tool with another name and never shortens one. Rename such a tool.
- **Kill switch.** Suspending the agent in LumoAuth blocks its next tool call at most 60 seconds later with the default settings.
- **What the Guard does not see.** A tool that was not wrapped, code that calls a tool's function directly, and tools that the model provider runs on its own servers. Each framework page of the documentation lists the calls that its adapter does not see.
