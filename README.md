# <img src="https://upload.wikimedia.org/wikipedia/commons/8/83/Steam_icon_logo.svg" width="32" height="32" alt="Steam"> Steamworks Skills for Claude Code

> A collection of [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for working with Valve's Steamworks tools — SteamCMD, and more to come.

---

## Available Skills

| Skill | Command | Description |
|-------|---------|-------------|
| **SteamCMD** | `/steamcmd` | Interactive assistant for SteamCMD — browse apps, view release branches & depots, download games, manage dedicated servers, validate files, and more |

More skills coming soon.

---

## Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed

### Setup

Clone this repo, then symlink the skills you want into a Claude Code skills directory:

```bash
# Clone the repo
git clone <this-repo-url> /path/to/steam-claude-skills

# Symlink into your personal skills (available in all projects)
ln -s /path/to/steam-claude-skills/steamcmd ~/.claude/skills/steamcmd

# Or symlink into a specific project (available only in that project)
ln -s /path/to/steam-claude-skills/steamcmd /path/to/my-project/.claude/skills/steamcmd
```

Or copy them directly:

```bash
cp -r /path/to/steam-claude-skills/steamcmd ~/.claude/skills/steamcmd
```

### Verify

Restart Claude Code (or start a new session). The skills should appear when you type `/`.

---

## Contributing

PRs welcome! Whether it's improving existing skills or adding new ones for other Steamworks tools, feel free to open a pull request.

---

## License

MIT
