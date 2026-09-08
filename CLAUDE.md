# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

comfy-cli is a command-line tool for installing and managing ComfyUI, a node-based AI workflow engine. It handles ComfyUI installation, custom node management, model downloading, and workspace management.

## Development Commands

### Setup
```bash
pip install -e .                    # Install in development mode
export ENVIRONMENT=dev              # Set development environment
pre-commit install                  # Install pre-commit hooks
```

### Testing
```bash
pytest                              # Run all tests
pytest --cov=comfy_cli --cov-report=xml .   # Run with coverage
pytest tests/comfy_cli/command/     # Run specific test directory
pytest tests/comfy_cli/command/test_command.py::test_name  # Run single test
```

### Linting
```bash
ruff check .                        # Run linter
ruff check . --fix                  # Auto-fix linting issues
ruff format .                       # Format code
```

### Running the CLI
```bash
comfy --help                        # Show help
comfy install                       # Install ComfyUI
comfy launch                        # Launch ComfyUI
comfy node install <node-name>      # Install custom node
```

## Architecture

### Entry Points
- `comfy_cli/__main__.py` - Main entry point calling `cmdline.main()`
- `comfy_cli/cmdline.py` - Typer CLI app definition with all top-level commands

### Core Managers (Singletons)
- **WorkspaceManager** (`workspace_manager.py`) - Manages ComfyUI workspace detection and selection with priority: specified > recent > current dir > default
- **ConfigManager** (`config_manager.py`) - Handles persistent config storage in `config.ini`, manages background process tracking
- **DependencyCompiler** (`uv.py`) - UV-based Python dependency resolution with GPU-aware PyTorch index selection

### Command Structure
Commands are organized under `comfy_cli/command/`:
- `install.py` - ComfyUI installation with GPU detection
- `launch.py` - Server launching with background mode support
- `run.py` - Workflow execution via WebSocket API
- `custom_nodes/command.py` - Node management (install/update/enable/disable), interfaces with ComfyUI-Manager's cm-cli.py
- `custom_nodes/bisect_custom_nodes.py` - Binary search for problematic custom nodes
- `models/models.py` - Model downloading from CivitAI/HuggingFace with hash verification
- `pr_command.py` - PR cache management for frontend testing

### Registry Integration
`comfy_cli/registry/` handles the ComfyUI node registry:
- `api.py` - REST API client for registry.comfy.org
- `config_parser.py` - Parses pyproject.toml for node publishing
- `types.py` - Data classes for API responses

### Key Patterns
- **Singleton pattern**: `@singleton` decorator in `utils.py` used for managers
- **Typer for CLI**: All commands use Typer with `@app.command()` decorators
- **Rich for output**: Console output uses Rich library for formatting
- **ComfyUI-Manager integration**: Many node commands delegate to `cm-cli.py` via `execute_cm_cli()`

### Workspace Resolution Priority
1. `--workspace=<path>` flag
2. `--recent` flag (most recent workspace)
3. `--here` flag (current directory)
4. Current directory if it's a ComfyUI repo
5. Default workspace set via `comfy set-default`
6. Most recent workspace from config
7. Fallback: `~/comfy` (Linux) or `~/Documents/comfy` (Windows/macOS)

## Key Files

| File | Purpose |
|------|---------|
| `cmdline.py` | Main CLI definition, global options (--workspace, --recent, --here) |
| `workspace_manager.py` | Workspace detection, comfy-lock.yaml handling |
| `config_manager.py` | Persistent config, background process management |
| `uv.py` | Dependency compilation with UV, GPU-specific PyTorch indexes |
| `constants.py` | URLs, paths, enums (GPU_OPTION, OS, CUDAVersion) |
| `env_checker.py` | System environment detection (Python, GPU, conda) |

## Testing Notes

- Tests use pytest with fixtures in individual test files
- Mock ComfyUI workspace structure exists in `tests/uv/mock_comfy/`
- E2E tests in `tests/e2e/` require actual ComfyUI installation
- The `g_exclusivity` validator in `cmdline.py` needs `reset_for_testing()` between tests that use mutually exclusive options

## Environment Variables

- `ENVIRONMENT=dev` - Use localhost API endpoint
- `ENVIRONMENT=staging` - Use staging API
- `CIVITAI_API_TOKEN` - CivitAI model download token
- `HF_API_TOKEN` - HuggingFace model download token
