## gzip-compression

gzip-compression benchmark to represent realistic disk IO-heavy applications.
**Library** : gzip, os

**Input**(test-event) example:
```json
{
    "file_size": [FILE SIZE MB]
}
```

**Output** : disk write latency(/tmp/) and gzip compress latency