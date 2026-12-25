# jsonl-tools

`jq`-free helpers for JSONL streams: `dedupe`, `sample`, `head`.

```bash
cat data.jsonl | jsonl-tools dedupe --key id > clean.jsonl
```
