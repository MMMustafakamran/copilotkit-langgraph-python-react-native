# Findings: CopilotKit docs, LangGraph (Python) + React Native

Open doc defects for https://docs.copilotkit.ai/react-native/langgraph-python, found by following each page verbatim in this harness and probing every page on an Android emulator in CI (`mode=probe`, 2 runs for every failing page).

Stack: `@copilotkit/react-native` 1.90.2, `@copilotkit/runtime` 1.90.2, `@ag-ui/client` 1.0.5, React Native 0.88.1 (React Native CLI), React 19.3.0, Expo 58.0.26 (Expo modules), `react-native-streamdown` 0.3.0, `react-native-worklets` 0.14.0, `react-native-reanimated` 4.8.0, `@babel/core` 7.29.13 / `@babel/traverse` 7.29.14 (pinned, see #14) · `copilotkit` 0.1.97, `ag-ui-langgraph` 0.1.0, `langgraph` 1.2.24, `langchain` 1.5.2, `langchain-openai` 1.8.5, FastAPI 0.165.0 · Node 26.7.0, npm 12, Python 3.13.15 · Android emulator API 36 (x86_64) · Microsoft Windows 11 Pro · docs snapshot 2026-11-30.

## Dev blockers

### [State Rendering](https://docs.copilotkit.ai/react-native/langgraph-python/generative-ui/state-rendering)

**#1** The frontend renders a `researcher` agent's `status`, `draft`, `completed` and `total`, but the page never gives that agent: its LangGraph code is the Shared State notes agent (`shared_state_read_write.py`, `create_agent(..., tools=[set_notes])`), which writes only `notes`.
- **Doc:** "To check it, ask the researcher agent to write a report. The status line and the counter change while the agent runs, and the draft grows as the agent updates `draft` in its state."
- **Result:** the agent writes the report in the chat, but `ResearchProgress` stays at "Idle" / "0 of ? complete" (CI probe run 46416239935); nothing on the page writes those keys. The harness registers the shown agent as `researcher` (`CHANGED:` wiring in `MyCopilotApp/runtime/pages-server.ts`).

### [Sub-agents](https://docs.copilotkit.ai/react-native/langgraph-python/multi-agent/subagents)

**#2** The page has no React Native frontend. The prose ends with "On the frontend, the delegation log is a reactive render of the `delegations` slot" and no code; the Code tab beside the demo has only the web (Next.js) app (`page.tsx` with `"use client"` and `@copilotkit/react-core/v2`, `delegation-log.tsx`, `route.ts`), which does not run in React Native.
- **Confirmed by harness:** `MyCopilotApp/pages/subagents/src/DelegationLog.tsx` (`ADDED:`) renders `delegations` with the Shared State page's `useAgent` pattern; the agent is the Code tab's `subagents.py`.

### [Agent Config](https://docs.copilotkit.ai/react-native/langgraph-python/agent-config) (linked from Configurable)

**#3** The page has no React Native frontend. It says "your UI will own a typed config object that the agent reads on every run" and "Change the tone in your UI and send a message", but shows no UI code; the Code tab beside the demo has only the web (Next.js) app (`page.tsx` with `<CopilotKit>` from `@copilotkit/react-core/v2`, `config-card.tsx` built from `<select>` elements, plus `demo-layout` / `config-context-relay` modules it imports and never shows).
- **Confirmed by harness:** `MyCopilotApp/pages/agent-config/src/ConfigCard.tsx` (`ADDED:`) publishes `{ tone, expertise, responseLength }` with `useAgentContext`; the agent is the Code tab's `agent_config_agent.py`.

## Minor notes

- **#14** A fresh install today resolves `@babel/core` / `@babel/traverse` 7.29.16, which makes every reply rendered with `@copilotkit/react-native/components` crash (`[Worklets] Tried to synchronously call a Remote Function`, from `remend`). Pinned in the harness to 7.29.13 / 7.29.14.
- **#4** Guide pages set `runtimeUrl = "http://localhost:8200/api/copilotkit"`; on the Android emulator `localhost` is the device (the comment points to the quickstart's `10.0.2.2`).
- **#13** Quickstart: sets up only CopilotKit's built-in agent. Serving a LangGraph graph is shown only on Readables ("Serve the agent with FastAPI", which links to the web quickstart for the runtime route); the harness serves every page's graph that way (`backend/agent_server.py`, `ADDED:`).
- **#5** Tool Call Rendering: `tool_rendering_agent.py` stops after `get_weather` and never builds the agent (`create_agent`, `before_model`, `choice`, `randint` imported, unused).
- **#6** Pausing the Agent for Input: `interrupt_agent.py` stops after `schedule_meeting` and never builds the agent.
- **#7** Shared State / State Rendering: `shared_state_read_write.py` shows only the `create_agent(...)` call; its imports, `AgentState`, `set_notes` and `PreferencesInjectorMiddleware` are never shown.
- **#8** Agent Read-Only Context: `readonly_state_agent_context.py` shows the `create_agent(...)` call without its imports.
- **#9** Headless Interrupts: the agent shown is `frontend_tools.py`, which never pauses; the interrupt agent is on Pausing the Agent for Input (linked), used here.
- **#10** Readables: `YourComponent.tsx` imports `useAgentContext` from the web package `@copilotkit/react-core/v2` and returns `<>...</>` (bare text, which throws on React Native); the custom-graph `AgentState` body is only a comment (SyntaxError) and no graph is built from `chat_node`.
- **#11** Guardrails & DLP: `tools=[...]` makes `create_agent` raise `ValueError: The first argument must be a string or a callable with a __name__`; `screen_input`, `redact_sensitive` and `tool_call_allowed` are left to the reader.
- **#12** Governed Action Approval UI (useInterrupt path): `agent.py` shows only the `send_email` tool; the agent around it and `deliver_email` are left to the reader.
- **#15** Configurable: Python fragments only (`graph` and `AgentState` are never defined on the page); run with `build_agent` around the Frontend Tools graph.
- **#16** Subgraphs: no code on the page; "All you need to do is subscribe to the agent state in your frontend:" is followed by nothing, and the Code tab beside the demo shows the Sub-agents web demo (`subagents.py`, Next.js `page.tsx`), no subgraph.
- **#17** Markdown Rendering and Multimodal Attachments: the message list the snippets plug into is left to the reader (harness list added).
- **#18** Prebuilt Components / Markdown: `react-native-streamdown` needs `react-native-worklets` Bundle Mode (Babel plugin, Metro config, a Metro patch), only described in that library's own guide.
- **#20** Components as Tools: the agent shown (`frontend_tools.py`, "You are a helpful, concise assistant.") is never told to supply data, so "a bar chart of quarterly sales" draws the chart with no values (2 of 2 CI probe runs: title only, then Q1–Q4 at zero) and asks for the figures; the page says it "renders in the chat with the data from the agent".
- **#19** Pausing the Agent for Input: `interrupt_agent.py` uses `ZoneInfo("America/Los_Angeles")`, which needs the `tzdata` package on Windows (no system time zone database); the page doesn't say so.
