# Changelog

All notable changes to Gas Town will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial Gas Town HQ workspace structure
- Multi-rig architecture for managing multiple projects
- Polecat worker agents with dedicated git worktrees
- Witness agents for polecat lifecycle management
- Refinery agents for merge queue processing
- Mayor agent for global coordination
- Deacon background patrol agent
- Beads issue tracking system with prefix-based routing
- Mail system for inter-agent communication
- Convoy system for tracking batches of work
- Hook-based work assignment (GUPP - Gas Town Universal Propulsion Principle)
- Handoff system for session continuity
- Plugin system for town-level automation
- Bash completion support
- tmux theme integration

### Commands
- Work Management: `sling`, `hook`, `done`, `convoy`, `handoff`, `park`, `resume`
- Agent Management: `polecat`, `witness`, `refinery`, `mayor`, `deacon`
- Communication: `mail`, `nudge`, `broadcast`, `escalate`
- Workspace: `rig`, `crew`, `worktree`, `init`, `install`
- Diagnostics: `status`, `doctor`, `feed`, `prime`, `audit`

## [0.1.1] - 2026-01-03

### Added
- Development release with core functionality
- Basic multi-agent workspace management
- Beads integration for issue tracking

## [0.1.0] - 2026-01-02

### Added
- Initial project structure
- Core `gt` CLI framework
- Basic rig and polecat management
