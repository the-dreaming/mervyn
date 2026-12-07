# Mervyn

**Reference:** Mervyn Pumpkinhead is the cynical, humorous janitor of the Dreaming. He works directly on maintaining the castle.

## Enable subagent tool on Pi

The tool subagent is not enabled by default. To enable it:
```bash
mkdir -p ~/.pi/agent/extensions/subagent ~/.pi/agent/agents
cp <path-to-pi-agent>/examples/extensions/subagent/{index.ts,agents.ts} ~/.pi/agent/extensions/subagent/
```
On macos with homebrew:
```bash
cp /opt/homebrew/lib/node_modules/@earendil-works/pi-coding-agent/examples/extensions/subagent/{index.ts,agents.ts} ~/.pi/agent/extensions/subagent/
```

## Mervyn workflows for Pi

> Architecture proposal; not yet implemented.

The goal is to reuse pipelines defined in configuration, enforcing step order without relying on the model to assemble them correctly on every call.

### Integration and enforcement

A Pi extension will register a `mervyn` tool. The orchestrator will be able to classify the task, choose a workflow, and select which optional steps to execute. Mervyn will execute the selected steps in their configured order and always include required steps.

Mervyn has an explicit session mode, controlled with `/mervyn on` and `/mervyn off`. While enabled, the extension restricts the orchestrator to the `mervyn` tool for tool-based work and blocks direct calls to other tools. Subagents launched by Mervyn retain the tools required for their work. The restriction applies to the orchestrator, not to those subagents.

This guarantees that tool-based work is routed through Mervyn while the mode is enabled; it cannot force the model to call a tool rather than answer in text or ask a clarifying question. Configuration or execution failures are returned as errors, with no automatic fallback to direct tool use. This is an orchestration policy, not a security sandbox. When the mode is enabled, even small tasks need a suitable Mervyn workflow; turn it off to allow direct tool use.

### Configuration

Proposed `.pi/mervyn/workflows/implement.yaml` example:

```yaml
name: implement
description: Investigate, plan, and implement a change
steps:
  - id: scout
    agent: scout
    required: false
    task: Find the code relevant to the task.
    inputs: [task]
    output: code_context

  - id: planner
    agent: planner
    required: false
    task: Create an implementation plan.
    inputs: [task, code_context]
    output: implementation_plan

  - id: worker
    agent: worker
    required: true
    task: Implement the change.
    inputs: [task, implementation_plan]
    output: implementation_result
```

The initial `task` artifact contains the request received by Mervyn. Each step receives only the artifacts declared in `inputs` and produces the artifact named in `output`, instead of automatically receiving the previous step's entire output through `{previous}`. The step instruction and the agent's system prompt are also part of its context.

The executor must validate the configuration and step selection before starting: step IDs and output artifact names must be unique, and each input must come from the initial task or an earlier selected step. If an optional step is omitted, no selected step may depend on its output. In this example, `worker` requires `planner`, which in turn requires `scout`; independent omissions would require different dependencies. On failure, execution must stop and report the failing step and error.

Mervyn's session mode is persisted in the session. The extension controls the active tool set and blocks disallowed orchestrator tool calls while the mode is on; it does not change the tools available inside subagent processes. The exact configuration fields and format, artifact representation, and integration with the existing `subagent` tool will be defined during implementation.
