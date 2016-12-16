The following opcodes might throw Excpetions according to the [JVM Spec](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-6.html#jvms-6.5).

| Opcode            | Possible Exceptions                                                             |
|-------------------|---------------------------------------------------------------------------------|
| `aaload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `aastore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ArrayStoreException` |
| `anewarray`       | `NegativeArraySizeException`                                                    |
| `areturn`         | `IllegalMonitorStateException`                                                  |
| `arraylength`     | `NullPointerException`                                                          |
| `athrow`          | `NullPointerException`, `IllegalMonitorStateException`                          |
| `baload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `bastore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `caload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `castore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `checkcast`       | `ClassCastException`                                                            |
| `daload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `dastore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `dreturn`         | `IllegalMonitorStateException`                                                  |
| `faload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `fastore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `freturn`         | `IllegalMonitorStateException`                                                  |
| `getfield`        | `NullPointerException`                                                          |
| `iaload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `iastore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `idiv`            | `ArithmeticException`                                                           |
| `invokedynamic`   | _any_                                                                           |
| `invokeinterface` | _any_                                                                           |
| `invokespecial`   | _any_                                                                           |
| `invokestatic`    | _any_                                                                           |
| `invokevirtual`   | _any_                                                                           |
| `irem`            | `ArithmeticException`                                                           |
| `ireturn`         | `IllegalMonitorStateException`                                                  |
| `laload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `lastore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `ldiv`            | `ArithmeticException`                                                           |
| `lrem`            | `ArithmeticException`                                                           |
| `lreturn`         | `IllegalMonitorStateException`                                                  |
| `monitorenter`    | `NullPointerException`                                                          |
| `monitorexit`     | `NullPointerException`, `IllegalMonitorStateException`                          |
| `multianewarray`  | `NegativeArraySizeException`                                                    |
| `newarray`        | `NegativeArraySizeException`                                                    |
| `putfield`        | `NullPointerException`                                                          |
| `return`          | `IllegalMonitorStateException`                                                  |
| `saload`          | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `sastore`         | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |