# LogBook (lb)

LogBook is a powerful, lightweight, and tag-based command-line utility for personal logging, journaling, and note-taking. It stores everything in a local SQLite3 database, providing a fast and searchable archive of your thoughts and activities.

## Installation

### 1. Install Ruby
Ensure you have Ruby installed on your system.

### 2. Install Dependencies
You can install the required gems via the included `Gemfile`:

```bash
bundle install
```

Alternatively, install them manually:
```bash
gem install sqlite3 thor colorize
```

### 3. Make Executable
Ensure the `lb` script is executable:
```bash
chmod +x lb
```

## Commands

```text
LogBook Utility (v5.11.1)

Usage:
  lb COMMAND [ARGS]

Commands:
  lb add TAGS [VALUE]        # Add entry or add tags to existing UUID
  lb bkup                    # Backup the database
  lb cal [DATE]              # Show calendar
  lb edit TARGET             # Edit an entry or tag stack
  lb flashback               # Show entries from this day in previous years
  lb help [COMMAND]          # Describe available commands or one specific command
  lb info                    # Show database info
  lb init SUBCOMMAND         # Initialize configuration or completions
  lb log [DATE] [SLICE]      # Show log (shortcuts: today, yesterday, week, month, year, last-week, last-month, 7days, 1yearago)
  lb ls [TAG_OR_UUID]        # List tags or entries
  lb mv OLD_TAG NEW_TAG      # Rename a tag
  lb push                    # Push entries to Joplin (Snapshot mode)
  lb rm TARGET [TARGETS...]  # Remove an entry, tag, or specific tags from a UUID
  lb search QUERY            # Search entries for text
  lb test                    # Run self-tests using a temporary database
  lb tree                    # Print a tree of all available commands
```

## Features

- **Tag-Based Organization:** Tag entries at creation or add tags to existing entries later.
- **Chronological Logs:** View your history with powerful date shortcuts like `today`, `yesterday`, `week`, or `1monthago`.
- **Searchable:** Full-text search across all your log entries.
- **Calendar View:** Visualize your logging activity with a grid calendar (`lb cal`).
- **Joplin Integration:** Export snapshots of your logs directly to Joplin.
- **Backups:** Automatic and manual compressed backups of your SQLite database.
- **Self-Testing:** Includes a built-in test suite to ensure everything is working correctly (`lb test`).

## Configuration

LogBook stores its configuration in `~/.config/lb/config.yml` and its database in `~/.local/share/lb/logbook.sqlite3`. You can override the data directory by setting the `LB_DATA_DIR` environment variable.

## License
MIT
