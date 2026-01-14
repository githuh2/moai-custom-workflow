# moai-custom-workflow

Custom SPEC workflow settings with archive support for MoAI-ADK projects.

## Features

- **SPEC Archive Configuration**: Settings for archiving completed SPECs
- **Project-specific Settings**: Protected from MoAI-ADK updates
- **Flexible Options**: Enable/disable, auto-move, ask-on-complete

## Installation

### Via Git URL

```bash
/plugin install githuh2/moai-custom-workflow
```

### Manual Installation

1. Copy `config/sections/spec-workflow.yaml` to your project's `.moai/config/sections/`
2. The settings will be automatically loaded by MoAI-ADK

## Configuration

### spec-workflow.yaml

```yaml
spec_workflow:
  archive:
    enabled: true              # Enable archive feature
    path: .moai/specs/archive  # Archive destination path
    ask_on_complete: true      # Ask user before archiving
    auto_move: false           # Auto-move without asking
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enabled` | boolean | `true` | Enable/disable archive feature |
| `path` | string | `.moai/specs/archive` | Archive destination path |
| `ask_on_complete` | boolean | `true` | Ask user before archiving |
| `auto_move` | boolean | `false` | Auto-move without user confirmation |

## Requirements

This plugin provides **configuration only**. To enable the archive workflow:

1. Install this plugin (provides settings)
2. Ensure your project's `3-sync.md` includes Step 2.5 (Archive Completed SPECs)

### 3-sync.md Integration

If your MoAI-ADK version doesn't include Step 2.5, you need to add it manually. See the [3-sync archive patch](docs/3-sync-patch.md) for instructions.

## Usage

After installation, the `/moai:3-sync` command will:

1. Complete normal sync operations
2. Check `spec-workflow.yaml` settings
3. If `ask_on_complete: true`, ask user about archiving
4. Move completed SPECs to archive path

## License

MIT
