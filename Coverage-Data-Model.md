

| Entity     | Identity within Scope  | References   |
| ---------- | ---------------------- | ------------ |
| `IBundleCoverage` | *none, only application specific* | `IPackageCoverage*` |
| `IPackageCoverage` | `name` package name within bundle | `IClassCoverage*`, `ISourceFileCoverage*` |
| `ISourceFileCoverage` | `name` local file name within package| - |
| `IClassCoverage` | `id` global, `name` within bundle | `ISourceFileCoverage*` |
| `IMethodCoverage` | `name` + `desc` *not used* | - |