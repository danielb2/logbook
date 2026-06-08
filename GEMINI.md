# LogBook (lb)

A comprehensive personal logging and journaling utility written in Ruby.

## Project Overview
LogBook is a command-line tool designed for capturing and organizing short-form logs, notes, and events. It uses a tag-based system and stores all data in a local SQLite3 database.

### Key Technologies
- **Language:** Ruby
- **CLI Framework:** [Thor](http://whatisthor.com/)
- **Database:** SQLite3
- **Testing:** Minitest::Spec (integrated directly into the script)
- **Integration:** Supports pushing snapshots to [Joplin](https://joplinapp.org/)

## Building and Running

### Prerequisites
Ensure you have Ruby installed and the required gems:
```bash
gem install sqlite3 thor colorize
```

### Usage
The primary executable is the `lb` script in the root directory.
```bash
./lb help  # Show all commands
./lb add "work,urgent" "Fix the server"
./lb ls work
./lb log today
```

### Testing
LogBook includes an in-process test suite that exercises the CLI commands using a temporary database.
```bash
./lb test
```

## Architecture & Configuration
- **Storage:** Data is stored in `~/.local/share/lb/logbook.sqlite3` (overridable via `LB_DATA_DIR`).
- **Configuration:** Settings are managed in `~/.config/lb/config.yml`.
- **Backups:** The tool supports automatic and manual backups (`bkup` command) stored as compressed SQLite files.

## Development Conventions
- **Single File:** The entire application, including the test suite, is contained within the `lb` file.
- **Tagging:** Entries can have multiple comma-separated tags.
- **UUIDs:** Entries are identified by a 6-character hexadecimal UUID for easy reference in commands like `edit` or `rm`.
- **YAML Editing:** The `edit -y` command allows for bulk updates of entry content, tags, and timestamps via a temporary YAML file.
