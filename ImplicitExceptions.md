The following opcodes might throw Excpetions according to the [JVM Spec](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-6.html#jvms-6.5).

| Opcode        | Possible Exceptions                                                             |
|---------------|---------------------------------------------------------------------------------|
| `aaload`      | `NullPointerException`, `ArrayIndexOutOfBoundsException`                        |
| `aastore`     | `NullPointerException`, `ArrayIndexOutOfBoundsException`, `ArrayStoreException` |
| `anewarray`   | `NegativeArraySizeException`                                                    |
| `areturn`     | `IllegalMonitorStateException`                                                  |
| `arraylength` | `NullPointerException`                                                          |