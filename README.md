# Gas Town

A multi-agent workspace manager for coordinating AI coding assistants across distributed codebases.

## Overview

Gas Town (`gt`) manages teams of AI agents ("polecats") working on shared projects ("rigs"). It provides:

- **Work distribution**: Assign tasks to agents and track progress
- **Agent coordination**: Manage spawning, lifecycle, and communication
- **Issue tracking**: Built-in "beads" system for tracking work items
- **Merge queue**: Automated merge processing via "refinery" agents
- **Cross-rig work**: Seamless handoffs between projects

## Architecture

```
Town (~/gt)
├── mayor/          # Global coordinator
├── <rig>/          # Project container
│   ├── .beads/     # Issue tracking (gitignored)
│   ├── polecats/   # Worker git worktrees
│   ├── refinery/   # Merge queue processor
│   └── witness/    # Worker lifecycle manager
├── deacon/         # Background patrol agent
└── plugins/        # Town-level automation
```

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Town** | Workspace root containing all rigs |
| **Rig** | Container for a project (its own git repo) |
| **Polecat** | Worker agent with dedicated git worktree |
| **Witness** | Per-rig manager monitoring polecats |
| **Refinery** | Per-rig merge queue processor |
| **Mayor** | Global coordinator across all rigs |
| **Deacon** | Background patrol and health monitor |
| **Beads** | Issue/task tracking system |

## Installation

```bash
# Install gt CLI (requires Go 1.21+)
go install github.com/jvalentini/gas-town/cmd/gt@latest

# Create a new Gas Town workspace
gt install ~/my-town

# Initialize bash completion
source <(gt completion bash)
```

## Quick Start

```bash
# Create a new rig for a project
gt rig add my-project ~/code/my-project

# Spawn a polecat worker
gt polecat spawn my-project

# Assign work to a polecat
gt sling my-issue my-project

# Check town status
gt status

# View activity feed
gt feed
```

## Commands

### Work Management

| Command | Description |
|---------|-------------|
| `gt sling <issue> <rig>` | Assign work to an agent |
| `gt hook` | Show work on your hook |
| `gt done` | Signal work ready for merge |
| `gt convoy list` | View active work batches |
| `gt handoff` | Hand off to next session |

### Agent Management

| Command | Description |
|---------|-------------|
| `gt polecat spawn <rig>` | Create a new worker |
| `gt polecat list [rig]` | List workers |
| `gt witness` | Manage polecat monitoring |
| `gt refinery` | Manage merge queue |

### Communication

| Command | Description |
|---------|-------------|
| `gt mail inbox` | Check messages |
| `gt mail send <addr>` | Send a message |
| `gt nudge <agent>` | Send reliable message |
| `gt broadcast` | Message all workers |

### Diagnostics

| Command | Description |
|---------|-------------|
| `gt status` | Overall town status |
| `gt doctor` | Run health checks |
| `gt feed` | Real-time activity feed |
| `gt prime` | Output role context |

## The Propulsion Principle

Gas Town operates on the **GUPP** (Gas Town Universal Propulsion Principle):

> When an agent finds work on their hook, they EXECUTE immediately.

No confirmation. No waiting. The hook IS the assignment. This enables:
- Autonomous operation without human polling
- Continuous throughput across agent sessions
- Reliable handoffs between sessions

## Beads Issue Tracking

Gas Town includes a built-in issue tracker called "beads":

```bash
# Create an issue
bd new "Fix authentication bug" --type=bug

# List open issues
bd list --status=open

# Show issue details
bd show my-issue

# Close an issue
bd close my-issue -r "Fixed in commit abc123"
```

Beads support:
- Prefix-based routing to rigs (`wl-123` routes to worklog rig)
- Dependencies between issues
- Blocking/blocked relationships
- Automatic sync across worktrees

## Configuration

Gas Town uses the following configuration files:

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Agent instructions (role-specific) |
| `.beads/config.yaml` | Beads configuration |
| `.beads/routes.jsonl` | Prefix routing rules |
| `plugins/` | Town-level automation |

## License

MIT
