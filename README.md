<a href="https://zerodha.tech"><img src="https://zerodha.tech/static/images/github-badge.svg" align="right" alt="Zerodha Tech Badge" /></a>

# Whatomate

Modern, open-source WhatsApp Business Platform. Single binary app.

![Dashboard](docs/public/images/dashboard-light.png#gh-light-mode-only)
![Dashboard](docs/public/images/dashboard-dark.png#gh-dark-mode-only)

## Features

- **Multi-tenant Architecture**
  Support multiple organizations with isolated data and configurations.

- **Granular Roles & Permissions**
  Customizable roles with fine-grained permissions. Create custom roles, assign specific permissions per resource (users, contacts, templates, etc.), and control access at the action level (read, create, update, delete). Super admins can manage multiple organizations.

- **WhatsApp Cloud API Integration**
  Connect with Meta's WhatsApp Business API for messaging.

- **Real-time Chat**
  Live messaging with WebSocket support for instant communication.

- **Template Management**
  Create and manage message templates approved by Meta.

- **Bulk Campaigns**
  Send campaigns to multiple contacts with retry support for failed messages.

- **Chatbot Automation**
  Keyword-based auto-replies, conversation flows with branching logic, and AI-powered responses (OpenAI, Anthropic, Google).

- **Canned Responses**
  Pre-defined quick replies with slash commands (`/shortcut`) and dynamic placeholders.

- **Voice Calling & IVR**
  Incoming and outgoing WhatsApp calls with IVR menus, DTMF routing, call transfers to agent teams, hold music, and call recording. See [calling docs](https://shridarpatil.github.io/whatomate/features/calling/).

- **Analytics Dashboard**
  Track messages, engagement, and campaign performance.

<details>
<summary>View more screenshots</summary>

![Dashboard](docs/public/images/dashboard-light.png#gh-light-mode-only)
![Dashboard](docs/public/images/dashboard-dark.png#gh-dark-mode-only)
![Chatbot](docs/public/images/chatbot-light.png#gh-light-mode-only)
![Chatbot](docs/public/images/chatbot-dark.png#gh-dark-mode-only)
![Agent Analytics](docs/public/images/agent-analytics-light.png#gh-light-mode-only)
![Agent Analytics](docs/public/images/agent-analytics-dark.png#gh-dark-mode-only)
![Conversation Flow Builder](docs/public/images/conversation-flow-light.png#gh-light-mode-only)
![Conversation Flow Builder](docs/public/images/conversation-flow-dark.png#gh-dark-mode-only)
![Templates](docs/public/images/11-templates.png)
![Campaigns](docs/public/images/13-campaigns.png)

</details>

## Installation

### Docker

The latest image is available on Docker Hub at [`shridh0r/whatomate:latest`](https://hub.docker.com/r/shridh0r/whatomate)

```bash
# Download compose file, sample config, and env file
curl -LO https://raw.githubusercontent.com/shridarpatil/whatomate/main/docker/docker-compose.yml
curl -LO https://raw.githubusercontent.com/shridarpatil/whatomate/main/config.example.toml
curl -L https://raw.githubusercontent.com/shridarpatil/whatomate/main/docker/.env.example -o .env

# Copy and edit config
cp config.example.toml config.toml
# Edit .env to set PostgreSQL credentials and timezone

# Run services
docker compose up -d
```

Go to `http://localhost:8080` and login with `admin@admin.com` / `admin`

__________________

### Binary

Download the [latest release](https://github.com/shridarpatil/whatomate/releases) and extract the binary.

```bash
# Copy and edit config
cp config.example.toml config.toml

# Run with migrations
./whatomate server -migrate
```

Go to `http://localhost:8080` and login with `admin@admin.com` / `admin`

__________________

### Build from Source

```bash
git clone https://github.com/shridarpatil/whatomate.git
cd whatomate

# Production build (single binary with embedded frontend)
make build-prod
./whatomate server -migrate
```

See [configuration docs](https://shridarpatil.github.io/whatomate/getting-started/configuration/) for detailed setup options.

## CLI Usage

```bash
./whatomate server              # API + 1 worker (default)
./whatomate server -workers=0   # API only
./whatomate worker -workers=4   # Workers only (for scaling)
./whatomate version             # Show version
```

## Developers

The backend is written in Go ([Fastglue](https://github.com/zerodha/fastglue)) and the frontend is Vue.js 3 with Oat UI (vendored, no Tailwind).
- If you are interested in contributing, please read [CONTRIBUTING.md](./CONTRIBUTING.md) first.

```bash
# Development setup
make run-migrate    # Backend (port 8080)
cd frontend && npm run dev   # Frontend (port 3000)
```

## License

See [LICENSE](LICENSE) for details.

## Jason Mohab-Ali

[Jason Mohab-Ali](https://jasonmohabali.nl) · [AI Buildprint](https://aibuildprint.nl/gratis)

<a href="https://jasonmohabali.nl"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/website.gif" height="44" alt="Website of Jason Mohab-Ali"></a>
<a href="https://www.youtube.com/@jasonmohabali"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/youtube.gif" height="44" alt="YouTube"></a>
<a href="https://www.instagram.com/jasonmohabali/"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/instagram.gif" height="44" alt="Instagram"></a>
<a href="https://www.linkedin.com/in/jasonmohab-ali/"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/linkedin.gif" height="44" alt="LinkedIn"></a>
<a href="https://www.tiktok.com/@jason.mohabali"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/tiktok.gif" height="44" alt="TikTok"></a>
<a href="https://www.threads.com/@jasonmohabali"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/threads.gif" height="44" alt="Threads"></a>
<a href="https://aibuildprint.nl"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/ai-buildprint.gif" height="44" alt="AI Buildprint"></a>
<a href="https://github.com/MHBL-WORLD/whatomate"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/607fd13d7d69bc4576694534371384b7b82c5b64/docs/images/buttons/star.gif" height="44" alt="Star this project on GitHub"></a>

[Prestige Player · MIT](https://github.com/Jasonmohab-ali/prestige-player/blob/607fd13d7d69bc4576694534371384b7b82c5b64/LICENSE)

<!-- jason-projects:start -->

## More projects by Jason Mohab-Ali

| [AI Buildprint](https://aibuildprint.nl) | [Prestige Player](https://github.com/Jasonmohab-ali/prestige-player) |
| :---: | :---: |
| <a href="https://aibuildprint.nl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/ai-buildprint.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/ai-buildprint.gif" alt="Follow a quote request from input through review to the result." width="420"></picture></a> | <a href="https://github.com/Jasonmohab-ali/prestige-player"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/prestige-player.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/prestige-player/1c5632268c1dbc83f652e33fc093d13f0b641ff3/docs/images/demo.gif" alt="Search captions, pick a chapter and switch player styles." width="420"></picture></a> |

| [AI Buildprint Studio](https://studio.aibuildprint.nl) | [AI Buildprint Agent](https://agent.aibuildprint.nl) |
| :---: | :---: |
| <a href="https://studio.aibuildprint.nl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/studio.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/studio.gif" alt="Choose a quote builder and browse the sample apps in Studio." width="420"></picture></a> | <a href="https://agent.aibuildprint.nl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/agent.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/agent.gif" alt="Switch between an email draft, an appointment and a quote." width="420"></picture></a> |

| [AI Buildprint MCP’s](https://aibuildprint.nl/gratis/mcp) | [Jason Mohab-Ali](https://jasonmohabali.nl) |
| :---: | :---: |
| <a href="https://aibuildprint.nl/gratis/mcp"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/mcp.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/mcp.gif" alt="Browse the MCP server introduction and the Notion link." width="420"></picture></a> | <a href="https://jasonmohabali.nl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/jason.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/jason.gif" alt="Explore the Software and Cases menus on Jason’s website." width="420"></picture></a> |

| [Servicedesk](https://jasonmohabali.dev) | [SEOs.studio](https://seos.studio) |
| :---: | :---: |
| <a href="https://jasonmohabali.dev"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/servicedesk.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/servicedesk.gif" alt="Select automation and preview the start date question." width="420"></picture></a> | <a href="https://seos.studio"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/seos.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/seos.gif" alt="See a sample homepage score and the checks behind it." width="420"></picture></a> |

| [FirstReply.nl](https://firstreply.nl) | [1Creation.app](https://1creation.app) |
| :---: | :---: |
| <a href="https://firstreply.nl"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/firstreply.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/firstreply.gif" alt="See the demo inbox with sample conversations and customer details." width="420"></picture></a> | <a href="https://1creation.app"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/1creation.png"><img src="https://raw.githubusercontent.com/Jasonmohab-ali/anti-slop-nl/a8d215836973904af6789e1c68da430fc8729b07/docs/images/screens/1creation.gif" alt="Explore a sample landing page and the workspace features." width="420"></picture></a> |

[Prestige Player](https://github.com/Jasonmohab-ali/prestige-player) · [Big Buck Bunny](https://peach.blender.org/) © Blender Foundation · [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)

<!-- jason-projects:end -->
