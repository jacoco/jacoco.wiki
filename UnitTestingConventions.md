# Naming Conventions for Test Methods

## Class Names

All test classes which should be executed need a `Test` suffix. If a unit test targets a specific class, the name is:

    <SutClass>Test

If there is no specific class (for example in case of componente/integration tests) the name should be

    <Topic>Test

If tests habe common base classes which should not be executed on its own, these abstract base classes are named `*TestBase`.


# Rules

1. **One Aspect per Test Case:** Each test case should cover only ony aspect. This allows prcise documentation (see naming conventions). In case of test failures we have a list of all broken aspects.