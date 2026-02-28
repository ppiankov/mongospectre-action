# MongoSpectre Action

GitHub Action for [MongoSpectre](https://github.com/ppiankov/mongospectre) — audit MongoDB collection and index usage in repository code against a live MongoDB instance.

## What it does

- Downloads MongoSpectre binary (auto-detects latest version)
- Scans your repository for MongoDB collection and index usage
- Checks those references against a MongoDB instance
- Optionally uploads SARIF results to GitHub Security tab
- Propagates exit codes for CI/CD gating

## What it does NOT do

- Does not modify MongoDB data, collections, or indexes
- Does not create or migrate database schema
- Does not require any MongoDB-side agents or plugins

## Usage

### Basic check

```yaml
- uses: ppiankov/mongospectre-action@v1
  with:
    uri: ${{ secrets.MONGODB_URI }}
```

### Fail on missing collections

```yaml
- uses: ppiankov/mongospectre-action@v1
  with:
    uri: ${{ secrets.MONGODB_URI }}
    fail-on-missing: 'true'
```

### SARIF upload to GitHub Security tab

```yaml
- uses: ppiankov/mongospectre-action@v1
  with:
    uri: ${{ secrets.MONGODB_URI }}
    format: sarif
    upload-sarif: 'true'
```

### Specific database

```yaml
- uses: ppiankov/mongospectre-action@v1
  with:
    uri: ${{ secrets.MONGODB_URI }}
    database: appdb
```

### Pin to specific version

```yaml
- uses: ppiankov/mongospectre-action@v1
  with:
    uri: ${{ secrets.MONGODB_URI }}
    version: '0.3.0'
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `uri` | Yes | — | MongoDB connection string |
| `repo-path` | No | `.` | Path to repository to scan |
| `database` | No | — | Target database name |
| `format` | No | `text` | Output format: `text`, `json`, `sarif`, or `spectrehub` |
| `fail-on-missing` | No | `false` | Exit with error if missing collections found |
| `baseline` | No | — | Path to baseline file for diff comparison |
| `version` | No | `latest` | MongoSpectre version (e.g., `0.3.0`) |
| `args` | No | — | Additional arguments passed to `mongospectre check` |
| `upload-sarif` | No | `false` | Upload SARIF to GitHub Security tab (requires `format: sarif`) |

## Outputs

| Output | Description |
|--------|-------------|
| `exit-code` | Exit code from `mongospectre check` (0=ok, 1=issues, 2=error) |
| `report-path` | Path to generated report file (json/sarif/spectrehub formats) |

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | All referenced collections and indexes were found |
| 1 | Issues found (missing collections or indexes, requires `--fail-on-missing`) |
| 2 | Configuration or connection error |

## License

MIT
