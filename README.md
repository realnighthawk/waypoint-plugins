<img src="waypoint/assets/logo.png" width="64" align="right" alt="Waypoint">

# Waypoint plugins

[Waypoint](https://waypoint.nighthawklabs.org) lets your agents use the devices you own: your Mac, your iPhone, your server and your Raspberry Pi. You
choose what is allowed on each. This is its plugin, one package for every agent: a connection, and a skill that says how to use it. Waypoint itself is
[here](https://github.com/realnighthawk/waypoint).

## Install

You need an account ([ask for one](https://accounts.nighthawklabs.org/waitlist)), or a
[Waypoint you run yourself](https://github.com/realnighthawk/waypoint#try-it).

### Claude Code

```sh
claude plugin marketplace add realnighthawk/waypoint-plugins
claude plugin install nighthawk-waypoint@waypoint
```

Then start a new session, type `/mcp` and sign in. The plugin is for the hosted Waypoint. For one of your own, add its address and the skill instead:

```sh
claude mcp add --scope user --transport http waypoint http://localhost:8100/hub/mcp
npx skills add realnighthawk/waypoint-plugins --skill waypoint -g -a claude-code
```

### Agents that install Agent Plugins

The [`waypoint`](waypoint) folder is an [Agent Plugins](https://agent-plugins.org) package.

### Any other agent

The connection and the skill, each with one command. They ask which of your agents to add it to.

```sh
npx add-mcp https://api.nighthawklabs.org/mcp --name waypoint -g
npx skills add realnighthawk/waypoint-plugins --skill waypoint -g
```

If your agent can't sign in by itself, give it this command as a local (stdio) MCP server. It opens the browser to sign in:

```sh
npx -y mcp-remote https://api.nighthawklabs.org/mcp 3334 --client-metadata-url https://api.nighthawklabs.org/oauth/agent-client.json
```

## What it can do

Whatever you allow on your devices, and nothing before you do. Tools can read and change things there: your calendar, reminders, notes and Chrome, for
example, and a device's camera, screen, microphone and speaker. On a phone, a message, an email or a call is only prepared, and you start it with a tap.
An agent that wants to keep watching, listening or reporting asks you first, on that device. Each device keeps a log of every use, and has a Stop.
The plugin keeps no password or token of yours: your agent signs in through the browser.

## Layout

```text
.claude-plugin/marketplace.json      the marketplace for Claude Code
waypoint/
├── plugin.json, mcp.json            Agent Plugins package
├── .claude-plugin/, .mcp.json       the same for Claude Code
├── assets/                          logo
└── skills/waypoint/SKILL.md         shared by both
```

## License

[Apache License 2.0](LICENSE).
