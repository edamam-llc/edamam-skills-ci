# edamam-skills-ci

Reusable GitHub Actions workflows that test an agent plugin packaged for several AI clients from one
repository, such as [edamam-skills](https://github.com/edamam-llc/edamam-skills).

They live in their own repo so the plugin repo contains only what ships to users. Plugin directories
and clients scan every file in a plugin repo: the Claude plugin directory accepts only Markdown,
text, JSON, YAML and images from non-verified organizations, and Hermes Agent blocks installing a
plugin whose files look risky, CI scripts included. A plugin repo using these workflows needs just
one short YAML file.

## Usage

Add this as `.github/workflows/ci.yml` in the plugin repo:

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "0 6 * * 1" # weekly, against each client's latest release
  workflow_dispatch:
permissions:
  contents: read
jobs:
  packaging:
    uses: edamam-llc/edamam-skills-ci/.github/workflows/packaging.yml@v1
  clients:
    uses: edamam-llc/edamam-skills-ci/.github/workflows/clients.yml@v1
    with:
      plugin-name: my-plugin
      skill: my-skill
      mcp-server-name: my-server        # omit these three if the plugin uses no MCP server
      mcp-url: https://example.com/mcp
      mcp-fake-authorization: "Bearer YOUR_API_KEY"
  mcp:                                  # omit if the plugin uses no MCP server
    uses: edamam-llc/edamam-skills-ci/.github/workflows/mcp-contract.yml@v1
    secrets: inherit
    with:
      mcp-url: https://example.com/mcp
      tool: my_tool
      arguments: '{"query": "example"}'
      expect: '.status == "ok"'
```

Reference a tag (`@v1`), not `@main`, so changes here reach plugin repos only when you move the tag.

## Expected plugin layout

One shared `skills/` folder, wrapped by a small manifest per platform:

| File | Platform |
| --- | --- |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code |
| `plugin.json` ([Agent Plugins](https://agent-plugins.org)) | GitHub Copilot, OpenAI Codex & ChatGPT, Kiro, Hermes |
| `.agents/plugins/marketplace.json` | OpenAI Codex & ChatGPT marketplace |
| `.cursor-plugin/plugin.json` | Grok Build (formerly Cursor), OpenClaw (installed through the Claude marketplace) |
| `.antigravity-plugin/plugin.json` | Antigravity |
| `gemini-extension.json` | Gemini CLI |

Only `.mcp.json` may configure the MCP server or reference a credential, through a sensitive Claude
Code `userConfig` option (`${user_config.KEY}`). Other platforms ship skills only, and users add the
MCP server themselves.

## `packaging.yml`

Static checks, no installs:

- the Agent Plugins and Antigravity manifests validate against their official schemas
- every manifest has the same version, and on pull requests a change to `skills/` or `.mcp.json`
  needs a higher version (Claude Code and Codex only refresh an installed plugin when it changes)
- no manifest other than the Claude plugin configures an MCP server or credential settings, and no
  file outside `.mcp.json` contains a dollar-brace placeholder that reads a value from the user's
  machine (the Claude plugin directory flags these)
- each `skills/<name>/SKILL.md` has a description and a `name` matching its folder

To run it locally from the plugin repo:

```bash
mkdir -p /tmp/schemas
curl -fsSL https://agent-plugins.org/schemas/1.0.0/plugin.schema.json -o /tmp/schemas/agent-plugins.schema.json
curl -fsSL https://antigravity.google/schemas/v1/plugin.json -o /tmp/schemas/antigravity.schema.json
pip install jsonschema
python ../edamam-skills-ci/scripts/check_packaging.py --schemas /tmp/schemas
```

## `clients.yml`

Installs each client on the runner (no logins, no AI model calls), installs the plugin from the
checkout into a throwaway home, checks the skill is found, and runs the manual MCP setup with a fake
key:

| Job | Checks |
| --- | --- |
| Claude Code | `claude plugin validate --profile directory --strict`, install, skill and MCP server present, `userConfig` filled with fake values (non-blocking: needs an OS keyring) |
| GitHub Copilot CLI | install, skill present, `copilot mcp add` writes the right config |
| OpenAI Codex CLI | marketplace add, install, skill present, `config.toml` MCP setup |
| Gemini CLI | extension install, skill listed, `gemini mcp add` writes the right config |
| Hermes Agent | official installer, install-time security scan must be "safe", install, skill registered, MCP config |
| Antigravity CLI | validate, install, skill listed, `mcp_config.json` setup |
| Grok Build CLI | validate, install, skill present, the user's `grok mcp add` replaces the server grok picks up from the Claude config |
| OpenClaw | marketplace install, enabled, skill eligible, the plugin brings no MCP server the user's `openclaw mcp add` doesn't replace, MCP config (non-blocking: on trial) |

Inputs:

| Input | Default | |
| --- | --- | --- |
| `plugin-name` | required | The plugin's name in its manifests |
| `skill` | required | A skill folder under `skills/` to look for in every client |
| `mcp-server-name`, `mcp-url` | empty | The MCP server users add manually; leave empty to skip the MCP checks |
| `mcp-fake-authorization` | `Bearer YOUR_API_KEY` | Fake header value for the MCP checks |
| `clients` | all eight | Space-separated subset: `claude copilot codex gemini hermes antigravity grok openclaw` |
| `claude-code-version`, `copilot-cli-version`, `codex-cli-version`, `gemini-cli-version`, `hermes-version`, `openclaw-version` | current pins | Versions for pull requests and pushes; scheduled runs use each client's latest release |
| `plugin-repository`, `plugin-ref` | the calling repo and commit | Test another repo or ref (used by the self-test) |

Antigravity and Grok always use their latest release: their installers can't pin a version.

## `mcp-contract.yml`

Calls the plugin's MCP server directly, the way its skills do, with a real key and no AI model.
Install checks can't see a server change that breaks a skill; this catches three kinds:

- **The tool's arguments:** the server still has the tool, and the call the skills make still fits
  its input schema (every required argument given, none it doesn't know).
- **A real call:** with the real key, the call succeeds and its result meets the `expect` condition.
- **A fake key:** the same call with `mcp-fake-authorization` is refused.

| Input | Default | |
| --- | --- | --- |
| `mcp-url` | required | The MCP server's URL |
| `tool` | required | The tool the skills call |
| `arguments` | required | JSON arguments for a call that should succeed, as the skills make it |
| `expect` | required | A `jq` condition on the tool's result (its JSON text content). Check stable facts, such as a status or a value above zero, not exact numbers that can change |
| `mcp-fake-authorization` | `Bearer YOUR_API_KEY` | Fake header value the server must refuse |

It needs a real key in a secret named **`MCP_AUTHORIZATION`**, holding the full `Authorization`
header value (for Edamam, `Bearer APP_ID:APP_KEY`). Use a key made for CI, and set the secret on
the organization, so both the plugin repo and this one (for its self-test) can read it. Callers pass
it with `secrets: inherit`: writing the secret's name into the plugin repo's `ci.yml` would put a
dollar-brace placeholder there, which the packaging check rejects. Pull requests from forks get no
secrets, so they run only the fake-key check; other runs fail without the secret.

## Changing these workflows

`self-test.yml` runs these workflows against edamam-skills on every pull request and push here, and
can be run by hand against any of its branches. When a change is green, tag it (`v1.x.y`) and move
the `v1` tag to it; plugin repos pick it up on their next run.

## License

Apache 2.0.
