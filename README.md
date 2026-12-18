# NexoraDesktop

**The PySide6 operator console for Nexora infrastructure.**

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Qt](https://img.shields.io/badge/Qt-PySide6-41CD52?logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![License](https://img.shields.io/badge/License-MIT-64748B)](LICENSE)

[Project home](https://github.com/kapusta123b/Nexora) · [Backend](https://github.com/kapusta123b/NexoraBackend) · [Agent](https://github.com/kapusta123b/NexoraAgent) · [Releases](https://github.com/kapusta123b/NexoraDesktop/releases)

NexoraDesktop is a native Qt application for operators. It provides a single interface for viewing registered agents, checking hardware and performance data, submitting predefined commands and inspecting command results. The application talks to NexoraBackend over HTTP; it does not connect directly to monitored hosts.

## Interface and features

### Dashboard

- Fleet totals and online/offline overview.
- Agent table with status and host information.
- Periodic refresh through a background poller.

### Agents and detail views

- Search and browse the registered agent list.
- Open an agent's detail view with status, hostname, IP, OS, uptime and last-seen information.
- Review overview, hardware inventory and performance sections.

### Performance views

The performance area separates telemetry into focused pages:

- **Compute** — CPU load, memory, swap, load average and CPU topology details.
- **Storage** — filesystem/device information, capacity and disk I/O indicators.
- **Network** — interface traffic, RX/TX throughput, packets, errors and drops.
- **Thermals** — available sensor readings and temperature history grouped by hardware/sensor.

Charts depend on data collected by the agent and on the capabilities of the monitored host. Empty graphs can mean that the host does not expose a particular metric or that the agent has not collected enough history yet.

### Command workflows

- **Detail Commands** — build a command for the currently selected agent, submit it and inspect its history.
- **Fleet Commands** — browse the predefined command catalog, filter by category, select a target agent and review command history.
- Dynamic form fields are generated from command metadata: text, numeric, boolean and choice inputs, with descriptions, defaults and a JSON payload preview.
- Risk labels and confirmation fields are shown for selected disruptive operations.

**Fleet Commands does not broadcast to every agent.** It is a central command browser that still requires selecting a target agent for an operation.

The command catalog currently contains 81 definitions across Docker, Docker Images, Docker Networks, Docker Volumes, Docker Compose, System, Processes, Services, Network, Storage and Diagnostics. The desktop keeps a parallel metadata map in `services/commands_map.py` so it can build forms without fetching schemas from the API. Keep that map coordinated with `NexoraAgent/commands/catalog.py`; the handler and validator on the agent remain authoritative for what can actually execute.

### Logs Inspector

The Logs page provides a focused workflow for retrieving and reviewing selected log sources:

- Docker container logs;
- Docker Compose logs;
- `systemd` service logs;
- journal errors;
- kernel messages;
- boot-journal errors.

It displays request history, command status, returned output and structured errors. It is a command-driven inspection tool, not a continuous log aggregation or streaming service.

### Settings

The Preferences page supports:

- backend API endpoint configuration and a connection test;
- automatic dashboard refresh on/off;
- refresh interval selection (5, 10, 30 or 60 seconds in the current UI);
- request timeout;
- confirmation prompts for dangerous commands;
- failure notifications.

Preferences are stored locally through Qt `QSettings`.

## Screenshots

<div align="center">

<img width="333" alt="Nexora performance dashboard" src="https://github.com/user-attachments/assets/c0c6292f-8ce9-4182-b533-fcc122c1c8ad" />
<img width="333" alt="Nexora agents list" src="https://github.com/user-attachments/assets/d7a601cb-0974-412b-b41d-0301414e2f89" />
<img width="333" alt="Nexora command builder" src="https://github.com/user-attachments/assets/4033c191-6b03-49b8-a134-35519e3319ad" />

</div>

## Architecture inside the desktop app

The UI is divided into controllers, API clients, pollers, stores and Qt workers:

```mermaid
flowchart TD
    UI[PySide6 UI] --> Controllers[Page controllers]
    Controllers --> Clients[Typed API clients]
    Controllers --> Stores[State stores]
    Pollers[Background pollers] --> Workers[Qt workers and signals]
    Workers --> Clients
    Clients --> API[NexoraBackend REST API]
    Workers --> Stores
    Stores --> UI
```

- `api/client.py` groups agent, command, metric and hardware API operations.
- Page controllers coordinate UI events and application workflows.
- Pollers and worker objects keep network requests off the UI thread.
- Stores provide shared state for pages that display the same agent or command data.
- `styles/theme.qss` contains the custom dark interface theme.

## Run from source

### Requirements

- Python 3.12 or newer is recommended for the current dependency set.
- A desktop environment supported by the installed PySide6/Qt wheels.
- Reachability to a NexoraBackend API endpoint.

### 1. Clone the repository

```bash
git clone https://github.com/kapusta123b/NexoraDesktop.git
cd NexoraDesktop
```

### 2. Install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3. Start the application

Run from the repository root so the relative stylesheet path can be resolved:

```bash
python main.py
```

The default API base URL in the current source is `http://127.0.0.1:8000/api/v1/`. If the backend is started with the supplied Docker Compose stack, Nginx publishes port `80` and the API service's port `8000` is internal to Docker. In that case, set the Desktop endpoint to:

```text
http://127.0.0.1/api/v1/
```

For a remote host, use the actual backend URL and include `/api/v1/`. The Settings page validates the URL shape and its Test connection action checks reachability of the agents endpoint; it does not authenticate an operator.

## AppImage and releases

The intended Linux distribution format is a versioned **AppImage** published as an asset on the [NexoraDesktop GitHub Releases page](https://github.com/kapusta123b/NexoraDesktop/releases). Binary artifacts should be attached to a release rather than committed to Git.

The current source repository contains the runtime requirements (including Nuitka), but it does not yet contain a maintained, tracked AppImage build workflow and packaging configuration. A release should therefore be considered available only when an actual AppImage asset and its checksum are attached to a GitHub Release. Do not assume that every source tag already has a downloadable binary.

## Current limitations

- There is no real operator login flow yet. `main.py` currently constructs `NexoraClient` with the literal placeholder token `TOKEN`.
- Changing the API endpoint in Settings does not provide credentials or implement authorization.
- Secure token storage and refresh-token handling are not implemented.
- The backend's current permissions are incomplete; desktop access must not be considered restricted by role or ownership.
- WebSocket/live-event support is experimental. The default backend Compose deployment does not expose a supported ASGI WebSocket service.
- The AppImage pipeline still needs to be made reproducible and maintained in this repository.

The planned authentication direction is OAuth2/OIDC Authorization Code with PKCE, with access tokens kept short-lived and refresh credentials stored using the operating system's secure credential service. That flow is **not implemented in the current code**.

## Repository layout

```text
NexoraDesktop/
├── api/                 # HTTP API clients
├── pages/               # Dashboard, agents, detail, commands, logs and settings
│   └── detail_pages/    # Overview, hardware and performance sub-pages
├── services/
│   ├── pollers/         # Periodic background refresh
│   ├── stores/          # Shared UI/application state
│   ├── widgets/         # Reusable cards, gauges and status widgets
│   └── workers/         # Qt background workers
├── styles/              # Theme and metric palette
├── ui/                  # Main window and UI components
├── main.py
├── requirements.txt
└── version.py
```

## License

MIT. See [LICENSE](LICENSE).
