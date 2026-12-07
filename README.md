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
