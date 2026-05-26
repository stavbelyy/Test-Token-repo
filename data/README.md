# Copilot Space Data

The source file is `copilot-space-data.jsonl`.

Each line must be valid JSON and use this shape:

```json
{
  "id": "unique-string-id",
  "title": "Short title",
  "content": "Main text content",
  "tags": ["tag-1", "tag-2"],
  "updated_at": "2026-01-01T00:00:00Z"
}
```

## Contribution rules

- Keep one JSON object per line (JSONL format)
- `id` values must be unique
- `updated_at` must be ISO-8601 UTC timestamp (ending with `Z`)
- Keep entries concise and relevant to Copilot Space
