# Naming Conventions for Test Methods

## Class Names

All test classes which should be executed need a `Test` suffix. If a unit test targets a specific class, the name is:

    <SutClass>Test

If there is no specific class (for example in case of componente/integration tests) the name should be

    <Topic>Test

If tests habe common base classes which should not be executed on its own, these abstract base classes are named `*TestBase`.

## Method Names

The method names follow this pattern:

    <sut>_should<expectedBehavior>_when<State>

| Part               | Description |
|--------------------|-------------|
| `sut`              | Name of the method which is tested if a specific method is tested. For constructors the name is `init`. If now specific method is tested (for example integration tests) this part can be omitted. |
| `expecteBehaviour` | Description of the expected behavior. |
| `state`            | If the test is executed on a specific pre-condition, this should be named here. If the test does not require a specific state, this part can be omitted. |

Examples:

    @Test
    public void hashCode_shouldReturnSameValue_whenAllAttributesAreIdentical()

    @Test
    public void visitField_shouldThrowIllegalStateException_whenJaCoCoInstrumentationFieldIsSupplied()

    @Test
    public void shouldInsertFrames_whenClassFileWithVersion16IsProvided()



# Rules

1. **One Aspect per Test Case:** Each test case should cover only ony aspect. This allows prcise documentation (see naming conventions). In case of test failures we have a list of all broken aspects.