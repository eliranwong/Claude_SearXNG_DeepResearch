# Claude Code Plugin - Deep Research Skill using SearXNG

This plugin extends Claude Code with custom web search and deep research skills powered by a local, privacy-respecting **SearXNG** instance. It allows Claude to perform online searches and conduct thorough, multi-source research tasks directly from the terminal without compromising user privacy.

## Key Features
- **Privacy-First Search (`/web-search`)**: Retrieve search results aggregated from multiple engines through a local SearXNG instance, ensuring zero user tracking or profiling.
- **In-Depth Research (`/deep-research`)**: Perform recursive, multi-step search and content extraction using SearXNG and WebFetch, synthesizing detailed research reports with inline citations.
- **Configurable Depth**: Choose between `quick`, `medium`, or `deep` research modes to balance time and thoroughness.

# Install SearXNG

Assuming you have Docker installed, run the following commands to install SearXNG:

> For Linux users, run:

```
mkdir -p ./searxng/core-config/
cd ./searxng/
curl -fsSL \
    -O https://raw.githubusercontent.com/searxng/searxng/master/container/docker-compose.yml \
    -O https://raw.githubusercontent.com/searxng/searxng/master/container/.env.example
cp -i .env.example .env
# edit the default port
sed -i 's/^#SEARXNG_PORT=8080/SEARXNG_PORT=4000/' .env
# edit API output format
sed -i 's/    - html/    - html\n    - json\n    - csv/' core-config/settings.yml
# start the service
docker compose up -d
```

> For macOS users, run:

```
mkdir -p ./searxng/core-config/
cd ./searxng/
curl -fsSL \
    -O https://raw.githubusercontent.com/searxng/searxng/master/container/docker-compose.yml \
    -O https://raw.githubusercontent.com/searxng/searxng/master/container/.env.example
cp -i .env.example .env
# edit the default port
sed -i '' 's/^#SEARXNG_PORT=8080/SEARXNG_PORT=4000/' .env
# edit API output format
sed -i '' 's/    - html/    - html\n    - json\n    - csv/' core-config/settings.yml
# start the service
docker compose up -d
```

**Remarks**: The installation scripts above changes the SearXNG default port from `8080` to `4000`. If you use another port, manually edit the files `user-plugins/searxng-research/skills/web-search/SKILL.md` and `user-plugins/searxng-research/skills/deep-research/SKILL.md` and change the port number 4000 to the one you use.

For more details, read https://docs.searxng.org/admin/installation-docker.html#installation-container

# Install Plugin `searxng-research`

1. Copy the directory `user-plugins` into  `~/.claude/plugins/`.

Remarks: If you already have `~/.claude/plugins/user-plugins/.claude-plugin/marketplace.json` file, then you should manually merge the `user-plugins/.claude-plugin/marketplace.json` file, provided in this repository, to your existing `~/.claude/plugins/user-plugins/.claude-plugin/marketplace.json` file. Please be careful not to overwrite the entire file, but only to merge the `plugins` array.

2. Start Claude Code and run the following commands:

```
/plugin marketplace add ~/.claude/plugins/user-plugins
/plugin install searxng-research
/reload-plugins
```

3. Restart Claude Code.

# Interactive Mode

After restarting the Claude Code, the skills should appear as:

- /web-search <query>
- /deep-research <topic> [depth:quick|medium|deep]

# Non-interactive Mode

```
claude -p "Web search on Quantum Computing recent advances"
```

Or:

```
claude -p "Deep research on Quantum Computing recent advances"
```

Or:

```
claude -p "Deep research on Quantum Computing recent advances depth:deep focus:technical architecture"
```

# Bypass Permissions [Optional]

**Warning**: The following method overrides ALL permissions and allows Claude to perform any action it deems necessary. Use this ONLY if you understand the risks involved.

If you want to bypass the repetitive permission prompts during the deep research, you can add the following to your `~/.claude/settings.json` file:

```
  "permissions": {
    "defaultMode": "bypassPermissions"
  },
  "skipDangerousModePermissionPrompt": true,
  "skipWorkflowUsageWarning": true
```

**Disclaimer**: Use this setting with caution. It overrides all permissions and allows Claude to perform any action it deems necessary. Use at your own risk.  I take no responsibility for any damages caused by using this setting.

# Use Claude Code with Azure Models [Optional]

Assuming you have models deployed via Azure, run or add to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.) the following commands (replace the placeholders with your actual values):

```bash
export ANTHROPIC_AUTH_TOKEN=<your_api_key>
export ANTHROPIC_BASE_URL=https://<your_project_name>.services.ai.azure.com/anthropic/
export ANTHROPIC_FOUNDRY_API_KEY=<your_api_key>
export ANTHROPIC_FOUNDRY_BASE_URL=https://<your_project_name>.services.ai.azure.com/anthropic/
export ANTHROPIC_MODEL=opusplan
export ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-4-5
export ANTHROPIC_DEFAULT_SONNET_MODEL=claude-sonnet-4-5
```

# Use Claude Code with Ollama Models [Optional]

Assuming you have ollama installed and running, run or add to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.) the following commands:

```bash
export ANTHROPIC_AUTH_TOKEN=ollama
export ANTHROPIC_API_KEY=""
export ANTHROPIC_BASE_URL=http://localhost:11434
export ANTHROPIC_MODEL=glm-5.3-flash:cloud
export CLAUDE_CODE_MAX_CONTEXT_TOKENS=256000
#export CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000
```
