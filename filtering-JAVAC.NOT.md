> **This page discusses a not yet available feature!**

## Description

## Source Example

```
boolean example(boolean x) {
  return !x;
}
```

## Bytecode Pattern

```
  ...
 L0
  IFNE L1
  ICONST_1
  GOTO L2
  ICONST_0
 L2
  ...
```
