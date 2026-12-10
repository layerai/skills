# Layer

Connect your [Layer](https://layer.ai) account to your agent. Generate images, 3D models,
video, and audio with the models enabled in your workspace, train styles from reference sets,
and run your saved workflows, all through Layer's remote MCP server.

## What's included

| File              | Purpose                                                                                                                                      |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `plugin.json`     | Agent Plugins manifest. OpenAI listing fields live under `extensions["com.openai"]`, Claude-only fields under `extensions["com.anthropic"]`. |
| `mcp.json`        | The Layer MCP server: `https://mcp.app.layer.ai/mcp`, Streamable HTTP.                                                                       |
| `skills/layer/`   | Onboarding skill: the generate loop, model choice, Creative Unit spending, and routing to the craft skills.                                  |
| `skills/layer-*/` | Craft skills: sprites, tilesets, textures, video, audio, game UI, UA creatives, and more.                                                    |

## Authentication

Your client handles OAuth. There is no API key and no secret in this plugin. On first use,
your client asks you to connect your Layer account.

## Privacy

Layer's subprocessors are listed at
[trust.layer.ai/subprocessors](https://trust.layer.ai/subprocessors).

## Capabilities

- **Generate** images, 3D, video, and audio with single-model runs and multi-step workflows.
- **Estimate** the creative-unit (CU) cost of any generation before running it.
- **Browse** base models across every modality.
- **Train** styles from reference sets.
- **Manage** workspaces, projects, runs, and file uploads.

The server also ships instruction tools (`get_instructions`, `get_model_run_guide`,
`get_workflow_instructions`) that give your agent current usage guidance at runtime.

## Install

See [github.com/layerai/skills](https://github.com/layerai/skills#install).

## License

MIT © Layer
