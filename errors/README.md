# Error Catalog — tellmesh/nl2uricontrol

Consumer error catalog required by `wellmanifest/logs`, derived from `src/nl2uricontrol/generator.py`.

## Exception Classes

| Exception | Source | Summary |
| --- | --- | --- |
| `MarkpactGenerationError` | `src/nl2uricontrol/generator.py` | Raised (`ValueError` subclass) when Markpact generation fails, such as a missing URI prefix or invalid input specification. |
