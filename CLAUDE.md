# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is **claude-code-sync**, a tool for synchronizing Claude Code conversations across multiple machines using git with optional encryption.

Claude Code stores conversations locally in `~/.claude/`, which means:
- Conversations are machine-locked by default
- No built-in sync between computers
- Loss of conversations if machine fails
- Cannot share conversations with team members

This tool solves these problems by providing git-based sync with encryption support.

## Project Architecture

### Core Components

**Configuration System** (`lib-claude-sync.sh`)
- Two-layer configuration: env vars > local config
- Defaults hardcoded in `load_config()`, overridable via `.claude-sync-config.local`
- Validates required settings before operations
- `show_version()` function reads from VERSION file

**Sync Scripts**
- `claude-sync-init` - Clones conversations repo from remote, handles encryption unlock
- `claude-sync-push` - Merges local conversations to git remote (includes session consolidation)
- `claude-sync-pull` - Pulls and merges remote conversations locally
- `claude-sync-status` - Shows configuration and sync state
- `claude-sync-consolidate` - Manually consolidates conversations with same sessionId

**Backup System**
- `claude-backup` - Creates timestamped tar.gz backups
- `claude-restore` - Restores from backup with safety measures
- `claude-backup-list` - Lists available backups
- Auto-cleanup based on retention policy

**Security/Encryption**
- `claude-enable-encryption` - Sets up git-crypt for transparent encryption
- `claude-restore-encryption-key` - Helps restore keys from KeePass/password manager
- Base64 key export for easy storage

**Utilities**
- `claude-migrate-project` - Updates conversation paths when moving/renaming projects

**Configuration**
- `claude-config` - Interactive wizard for first-time setup
- `.claude-sync-config.local` - Machine-specific settings (gitignored)
- `.claude-sync-config.example` - Template with full documentation

**Release Management**
- `claude-release` - Bumps version (patch/minor/major), updates VERSION and CHANGELOG.md
- `VERSION` - Single source of truth for version number

**Python Dependencies**
- Python 3.6+ required for UUID-based smart merge and session consolidation
- Uses stdlib only (json module) - no external dependencies

### Data Flow

```
~/.claude/                    conversations/              Git Remote
├── projects/                ├── projects/                (GitHub/Bitbucket)
├── file-history/    <--->   ├── file-history/    <--->   (encrypted)
├── todos/                   ├── todos/
└── history.jsonl            └── history.jsonl
```

**Sync Strategy:**
1. `claude-sync-init` clones from remote (or initializes fresh if empty)
2. For JSONL files (conversations, history): UUID-based smart merge combines entries from both versions
3. For other files: `rsync --update` (newer file wins by timestamp)
4. All machines accumulate conversations from all other machines
5. Git commits track which machine contributed which conversations
6. Session consolidation merges conversation files with the same sessionId

**Smart JSONL Merge** (lib-claude-sync.sh):
- `merge_jsonl` - UUID-based merge that deduplicates by UUID (keeping newer timestamp) or content hash (for entries without UUIDs)
- `sync_jsonl_dir` - applies smart merge to all JSONL files in a directory
- `consolidate_sessions` - merges conversation files with the same sessionId into a canonical file (filename matches sessionId)
- Prevents data loss when same conversation edited on multiple machines
- Inspired by claude-code-sync Rust implementation

### Design Decisions

**Why rsync --update?**
- Preserves newer files based on mtime
- Never deletes conversations from other machines
- Simple merge strategy that works across machines

**Why git-crypt?**
- Transparent encryption (files encrypted on remote, decrypted locally)
- No workflow changes after initial setup
- Standard tool, widely trusted

**Why local backups?**
- Safety net before first sync attempt
- Quick rollback if sync goes wrong
- Not synced to remote (local only)
- Configurable retention policy

**Why two-layer config?**
- Environment variables for temporary testing/overrides
- Local config for machine-specific settings (gitignored)
- Defaults in `lib-claude-sync.sh` ensure scripts work out of the box

**Why UUID-based smart merge?**
- Deduplicates conversation entries by UUID (unique identifier)
- Keeps entry with newer timestamp when same UUID appears on multiple machines
- Falls back to content-based deduplication for entries without UUIDs
- Sorts final output by timestamp to maintain conversation order
- Prevents duplicate messages after multi-machine editing

**Why session consolidation?**
- Claude Code may create multiple files for the same conversation session
- Consolidation merges files with matching sessionId into canonical file
- Canonical filename matches the sessionId
- Automatically runs during `claude-sync-push` to keep repo clean
- Can be run manually with `claude-sync-consolidate`

## Development Guidelines

### Adding New Commands

When adding new commands:
1. Source `lib-claude-sync.sh` for configuration
2. Add `--version` flag handling using `show_version "$SCRIPT_DIR" "command-name"`
3. Save/restore `ORIGINAL_DIR` (return user to starting directory)
4. Use `$CLAUDE_DATA_DIR` not hardcoded `~/.claude`
5. Make executable with `chmod +x`
6. Update README.md Commands Reference section

### Configuration Variables

Always use these variables from config:
- `$CLAUDE_DATA_DIR` - Claude's data directory (default: `~/.claude`)
- `$CLAUDE_SYNC_REMOTE` - Git remote URL (required, no default)
- `$CLAUDE_SYNC_BRANCH` - Git branch (default: `main`)
- `$CLAUDE_SYNC_ENCRYPTION` - Encryption enabled? (default: `false`)
- `$CLAUDE_BACKUP_RETENTION_DAYS` - Backup retention (default: `30`)
- `$CLAUDE_SYNC_VERBOSE` - Verbose output (default: `false`)
- `$CLAUDE_SYNC_COMMIT_MSG` - Commit message template (default: `Sync conversations - {date} {time} - {hostname}`)

### Adding a New Configuration Option

1. Add default to `load_config()` in `lib-claude-sync.sh`
2. Add to `.claude-sync-config.example` with documentation
3. Update `show_config()` to display it
4. Update `claude-config` wizard if user-facing
5. Document in CONFIGURATION.md and README.md

### Error Handling

- Use `set -e` for automatic error handling
- Validate config with `validate_config` before operations
- Return to original directory on all exit paths

### Testing

Test on multiple machines:
- Fresh install (no `~/.claude` exists)
- Existing conversations (merge scenario)
- After encryption enabled
- With non-standard `CLAUDE_DATA_DIR`
- Session consolidation (create files with same sessionId, verify merge)
- UUID-based merge (edit same conversation on two machines, verify deduplication)

### Smart Merge Implementation Details

The UUID-based smart merge is implemented in `lib-claude-sync.sh` using embedded Python:

**merge_jsonl function:**
- Reads two JSONL files (or handles missing files gracefully)
- Separates entries into two categories: UUID-based and non-UUID
- For UUID entries: uses UUID as key, keeps entry with newer timestamp
- For non-UUID entries: uses normalized JSON (sorted keys) as key for deduplication
- Combines all entries and sorts by timestamp
- Outputs to target file

**consolidate_sessions function:**
- Scans all projects in `~/.claude/projects/`
- Groups conversation files by their sessionId
- Identifies canonical file (filename matches sessionId) or uses first file
- Applies same UUID-based merge logic to combine all files in session
- Deletes non-canonical files after successful merge
- Reports number of sessions consolidated

Both functions use Python 3 for JSON parsing reliability and are called from bash scripts.

### Debugging

```bash
# See what config is active
claude-sync-status

# Test with verbose output
CLAUDE_SYNC_VERBOSE="true" claude-sync-push

# Check config loading
bash -x ./claude-sync-push 2>&1 | grep -A5 "load_config"

# Manually test session consolidation
claude-sync-consolidate

# Test merge on specific JSONL file (advanced)
# Create test files and source lib-claude-sync.sh to access merge_jsonl
```

## Project Standards

### File Naming
- Scripts: `claude-*` (no extension, executable)
- Configs: `.claude-sync-config*`
- Docs: `*.md` (uppercase for top-level docs)
- Library: `lib-claude-sync.sh`

### Git Commit Style

For sync commits (automated):
```
Sync conversations - YYYY-MM-DD HH:MM:SS - hostname
```

For development commits, use conventional commits:
```
feat: add retention policy for backups
fix: correct tar exclusion for custom data dir
docs: update configuration examples
```

### Releasing New Versions

```bash
./claude-release patch  # or minor, major
# Edit CHANGELOG.md with release notes
git push origin master --tags
```

See CONTRIBUTING.md for full release process.
