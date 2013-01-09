## Description

A finally block is executed in two situations:

1. The associated code block executes without exception
2. An exceptions occurs in the associated code block

For this the Java compiler emits the code in the finally block twice, which results in unexpected coverage results. E.g. a simple if statement within a finally block is reported as 4 branches.

## Filtering

## Source Example

## Bytecode Pattern