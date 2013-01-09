## Description

A `finally` block is executed in two situations:

1. The associated code block executes without exception
2. An exceptions occurs in the associated code block

For this the Java compiler emits the code in the `finally` block twice, which results in unexpected coverage results. E.g. a simple `if` statement within a `finally` block is reported as 4 branches.

## Filtering

The two identical should be merged blocks into a single one. Also probe information should be merged. For example if there are two branches A and B where A is covered in the normal case and B is covered in the exceptional case this should be reported as full branch coverage. 

## Source Example

	void write(File file, byte[] contents) throws IOException {
		OutputStream out = new FileOutputStream(file);
		try {
			out.write(contents);
		} finally {
			out.close(); // this block is emitted twice
		}
	}

## Bytecode Pattern

    label_1:
      <associated code block>
      GOTO label_4
    label_2:
      ...
    label_3:
      ASTORE n
      <finally code>
      ALOAD n
      ATHROW
    label_4:
      <finally code>


    Exception Table:
      [pc: label_1, label_2] -> label_3 when : any