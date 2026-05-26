# Test-Token-repo

This repository serves two purposes:

1. **Data source for Copilot Space**
2. **Platform to add data for Copilot Space**

## Repository structure

- `/data/copilot-space-data.jsonl` — canonical data source (one JSON object per line)
- `/data/README.md` — data schema and contribution instructions

## How to add data

1. Open `/data/copilot-space-data.jsonl`
2. Add a new JSON line that follows the schema in `/data/README.md`
3. Commit your change through a pull request