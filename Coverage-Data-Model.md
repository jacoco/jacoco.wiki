

| Entity     | Identity within Scope  | References   |
| ---------- | ---------------------- | ------------ |
| [`IBundleCoverage`](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/analysis/IBundleCoverage.java) | *none, only application specific* | `IPackageCoverage*` |
| [`IPackageCoverage`](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/analysis/IPackageCoverage.java) | `name` package name within bundle | `IClassCoverage*`, `ISourceFileCoverage*` |
| [`ISourceFileCoverage`](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/analysis/ISourceFileCoverage.java) | `name` local file name within package| - |
| [`IClassCoverage`](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/analysis/IClassCoverage.java) | `id` global, `name` within bundle | `IMethodCoverage*` |
| [`IMethodCoverage`](https://github.com/jacoco/jacoco/blob/master/org.jacoco.core/src/org/jacoco/core/analysis/IMethodCoverage.java) | `name` + `desc` *not used* | - |