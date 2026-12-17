---
'@mastra/observability': patch
---

`SensitiveDataFilter` no longer redacts fields named just `key` by default. Fields like a Knowledge sequence item's `properties.key`, cache keys and map entries now show in traces. Credential names such as `apiKey`, `api_key` and `privateKey` are still redacted. To keep redacting a bare `key`, pass `sensitiveFields` with `key` added to the default list. Fixes [#33738](https://github.com/mastra-ai/mastra/issues/33738).
