# sqlk

> A terminal-based SQL query tool with vim-like navigation, interactive table browsing, and Matrix-style loading animations.

![Home Screen](./assets/sqlk-home-screen.png)

[![Crates.io](https://img.shields.io/crates/v/sqlk.svg)](https://crates.io/crates/sqlk)
[![Rust Report Card](https://rust-reportcard.xuri.me/badge/github.com/sethrollinsbah/sqlk)](https://rust-reportcard.xuri.me/report/github.com/sethrollinsbah/sqlk)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

---

## Features

- **SQL file browsing** — open `.sql` files, navigate query blocks, and execute with a keypress
- **Interactive table viewer** — scroll, search, and explore results without leaving the terminal
- **Foreign key navigation** — auto-detects FK relationships; press `F` to follow a value to its related table
- **Charts** — visualize numeric columns directly in the TUI
- **Clipboard support** — yank rows (`yy`) or cells (`yiw`) to your system clipboard
- **Matrix animation** — animated loading screen while connecting (optional)
- **Vim keybindings** — `h/j/k/l`, `yy`, `yiw`, `/` search, and more

---

## Screenshots

| Query file view | Table viewer |
|---|---|
| ![Query view](./assets/sqlk-query-viwe.png) | ![Table view](./assets/sqlk-table-view.png) |

| Search mode | Cell info |
|---|---|
| ![Search](./assets/sqlk-search-mode.png) | ![Cell info](./assets/sqlk-table-cell-info.png) |

---

## Installation

### Homebrew

```bash
brew tap sethrollinsbah/sqlk
brew install sqlk
```

### Cargo

```bash
cargo install sqlk
```

### Build from source

```bash
git clone https://github.com/sethrollinsbah/sqlk
cd sqlk
cargo build --release
./target/release/sqlk --help
```

**Prerequisites:** Rust 1.70+, a terminal with Unicode support.

---

## Quick Start

**1. Add a `.env` file with your database URL:**

```bash
DATABASE_URL="postgresql://username:password@localhost:5432/mydb"
```

**2. Run sqlk against a SQL file:**

```bash
sqlk --file queries.sql
```

Navigate to a query block and press `e` to execute it. Results open in the table viewer.

---

## CLI Reference

```
sqlk [OPTIONS]

Options:
  -f, --file <FILE>              SQL file to open
  -e, --env <FILE>               Path to .env file [default: .env]
  -q, --query <QUERY>            Execute a SQL query directly
      --no-matrix                Skip the Matrix loading animation
  -t, --toast-level <LEVEL>      Notification level: DEBUG | INFO | WARN | ERROR [default: INFO]
  -h, --help                     Print help
  -V, --version                  Print version
```

**Examples:**

```bash
# Open a SQL file
sqlk --file queries.sql

# Use a specific env file
sqlk --env .env.staging --file queries.sql

# Run a one-off query
sqlk --query "SELECT * FROM users LIMIT 10"

# Skip the loading animation
sqlk --no-matrix --file queries.sql
```

---

## Keybindings

### File View

| Key | Action |
|-----|--------|
| `j` / `k` | Move down / up |
| `PageDown` / `PageUp` | Page navigation |
| `Home` / `End` | Jump to start / end |
| `e` | Execute query at cursor |
| `?` | Help |
| `q` / `Esc` | Quit |

### Table Viewer

| Key | Action |
|-----|--------|
| `h/j/k/l` or arrow keys | Navigate cells |
| `yy` | Copy entire row to clipboard |
| `yiw` | Copy current cell to clipboard |
| `/` | Search results |
| `F` | Follow foreign key |
| `c` | Toggle chart view |
| `K` | Cell info (type, FK relationships) |
| `?` | Help |
| `q` / `Esc` | Back to file view |

### Search

| Key | Action |
|-----|--------|
| `Enter` | Execute search |
| `Esc` | Cancel |
| `Backspace` | Delete character |

---

## Configuration

Config file location:
- **Linux / macOS:** `~/.config/sqlk/.sqlk.toml`
- **Windows:** `%APPDATA%\sqlk\.sqlk.toml`

```toml
env_file = ".env"

[matrix]
enabled = true
duration_ms = 6000
chars = "ﾊﾐﾋｰｳｼﾅﾓﾆｻﾜﾂｵﾘｱﾎﾃﾏｹﾒｴｶｷﾑﾕﾗｾﾈｽﾀﾇﾍ01"
width = 80
height = 24

[foreign_keys]
enabled = true

[foreign_keys.manual_mapping]
user_id = "users.id"
product_id = "products.id"

[database]
url = "postgresql://localhost:5432/mydb"
```

### Manual foreign key mapping

If sqlk doesn't auto-detect a relationship, add it manually:

```toml
[foreign_keys.manual_mapping]
author_id = "authors.id"
org_id    = "organizations.id"
```

---

## SQL File Format

sqlk parses query blocks separated by blank lines, comments, or semicolons:

```sql
-- List active users
SELECT id, email, created_at
FROM users
WHERE active = true
ORDER BY created_at DESC
LIMIT 50;

-- Revenue by product (last 30 days)
SELECT
    p.name,
    SUM(oi.quantity)          AS units_sold,
    SUM(oi.price * oi.quantity) AS revenue
FROM products p
JOIN order_items oi ON p.id = oi.product_id
WHERE oi.created_at > NOW() - INTERVAL '30 days'
GROUP BY p.id, p.name
ORDER BY revenue DESC;
```

Navigate between blocks in the file view and press `e` to run any one of them.

---

## Database Support

| Database   | Status |
|------------|--------|
| PostgreSQL | Full support |
| MySQL      | Planned |
| SQLite     | Planned |

---

## Neovim Plugin

Use sqlk from inside Neovim via [sqlk.nvim](https://github.com/sethrollinsbah/sqlk.nvim).

---

## Contributing

```bash
# Run tests
cargo test

# Development build with logging
RUST_LOG=debug cargo run -- --file test.sql
```

1. Fork the repo
2. Create a feature branch
3. Add tests for new functionality
4. Open a pull request

---

## Troubleshooting

**`No DATABASE_URL found`** — make sure `.env` exists and contains a valid `DATABASE_URL`.

**`relative URL without a base`** — your `DATABASE_URL` must start with `postgresql://`. Remove any surrounding quotes in the `.env` file.

**Matrix animation not rendering** — ensure your terminal supports Unicode, or disable it with `--no-matrix` or `matrix.enabled = false` in config.

**Table display looks broken** — check that your terminal font includes box-drawing characters and that color support is enabled.

---

## License

MIT — see [LICENSE](./LICENSE).
