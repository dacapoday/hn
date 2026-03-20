# hn

A CLI tool to browse and query the complete [Hacker News](https://news.ycombinator.com/) archive (2006–present) directly from [open-index/hacker-news](https://huggingface.co/datasets/open-index/hacker-news) via [DuckDB](https://duckdb.org/). No data downloads needed — queries run against remote Parquet files using HTTP range requests.

## Install

### Homebrew (macOS / Linux)

```sh
brew install duckdb
curl -fsSL https://raw.githubusercontent.com/dacapoday/hn/main/hn -o ~/.local/bin/hn
chmod +x ~/.local/bin/hn
```

Make sure `~/.local/bin` is in your `PATH`:

```sh
# Add to ~/.zshrc or ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
```

### From source

```sh
git clone https://github.com/dacapoday/hn.git
cd hn
cp hn ~/.local/bin/hn
```

### Requirements

- Python 3.8+
- [DuckDB CLI](https://duckdb.org/docs/installation/) (`brew install duckdb`)

No pip packages required. The script calls the `duckdb` binary directly.

## Usage

```
hn top                          # top posts in last 24h
hn top -n 10 -t 48              # top 10 in last 48h
hn 47438723                     # view post + comments
hn 47438723 -s time -n 50       # comments sorted by time
hn --csv top -n 10 > out.csv    # CSV output

hn trend                        # predefined topic overview
hn trend -y 2025 -p monthly     # monthly breakdown
hn trend rust                   # track "rust" over the years

hn sql "SELECT count(*) FROM hn_2025"
hn sql                          # interactive DuckDB shell
```

### Commands

| Command | Description |
|---------|-------------|
| `hn top [-n N] [-t H]` | Top posts in the last H hours, ranked by score + comments |
| `hn <id> [-n N] [-s score\|time] [-y Y]` | View a post and its comments |
| `hn trend [keyword] [-y Y] [-p monthly\|yearly]` | Topic trends or keyword tracking |
| `hn sql ["SQL"]` | Run raw SQL or start an interactive shell |

### Global flags

| Flag | Description |
|------|-------------|
| `--csv` | Output in CSV format (default: box) |

## SQL views

Three convenient aliases are available in both `hn sql "..."` one-liner mode and interactive mode:

| View | Scope |
|------|-------|
| `hn` | All data (~47M rows, 2006–present) |
| `hn_today` | Today's 5-minute live blocks |
| `hn_YYYY` | A specific year, e.g. `hn_2025` |

```sh
hn sql "SELECT count(*) FROM hn_2025 WHERE type=1"
hn sql "SELECT title, score FROM hn_2024 WHERE lower(title) LIKE '%rust%' ORDER BY score DESC LIMIT 10"
```

### Schema

| Column | Type | Description |
|--------|------|-------------|
| `id` | uint32 | Unique item ID |
| `type` | int8 | 1=story 2=comment 3=poll 4=pollopt 5=job |
| `"by"` | varchar | Author (reserved word — must quote) |
| `time` | timestamptz | Created time (displays in local timezone) |
| `title` | varchar | Title (stories, jobs, polls) |
| `text` | varchar | HTML body |
| `url` | varchar | External link |
| `score` | int32 | Upvotes − downvotes |
| `descendants` | int32 | Total comments in thread |
| `parent` | uint32 | Parent item ID (comments) |
| `kids` | uint32[] | Child item IDs |
| `dead` | uint8 | 1=flagged/killed |
| `deleted` | uint8 | 1=deleted |

## How it works

`hn` is a single-file Python script (~330 lines) that builds SQL queries and shells out to the `duckdb` CLI via `subprocess`. DuckDB's `httpfs` extension fetches Parquet column chunks on demand from Hugging Face — no data is saved to disk.

### Data source

The [open-index/hacker-news](https://huggingface.co/datasets/open-index/hacker-news) dataset organizes ~47M items as:

```
data/YYYY/YYYY-MM.parquet     monthly archives (regenerated daily at UTC midnight)
today/YYYY/MM/DD/HH/MM.parquet   5-minute live blocks
```

### Smart source selection

Different commands read different subsets to minimize network I/O:

| Command | Source | Reason |
|---------|--------|--------|
| `top` | Current month + today's blocks | Needs freshness, small range |
| `view` | Current year | Post and comments in same year |
| `trend` | Specified year or full scan | Aggregate across time |
| `sql` | User decides via aliases | Full flexibility |

`source_for_hours()` automatically includes the previous month's file when the time window crosses a month boundary. Windows > 31 days fall back to a full scan.

### Fallback mechanism

The `today/` live blocks may not exist yet (e.g. right after midnight UTC). `hn top` constructs two SQL variants — with and without today's blocks — and tries them in order via `run_trying()`. Data-source errors (HTTP 404, missing files) trigger the next fallback; real errors (syntax, etc.) fail immediately with the original message.

### Topic trends

`hn trend` without a keyword shows 17 predefined topics (AI/LLM, Rust, Python, etc.) counted by `LIKE` matching on story titles. These are local keyword rules, not categories from the data source. Run `hn trend -h` to see all topic definitions.

## License

MIT
