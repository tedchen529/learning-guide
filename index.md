# Prerequisites

In the early days of computing, programs were written in binary code, which was a sequence of 0s and 1s. Assembly language was then created as a human-readable representation of binary code. Both of these languages are considered to be low-level programming languages.

Higher-level programming languages like Java were then developed to make programming easier.

---

# Overview

To develop in Java, one needs to install a Java Development Kit (JDK). A JDK is a package of necessary tools, including a Java compiler and a Java Runtime Environment (JRE).

Strictly speaking, the JRE does not exist as a separate package anymore. JDKs now bundle the JRE components directly. Therefore, in the discussion below, JRE should be considered as a concept that encompasses these components.

The JRE includes a Java application launcher (command-line tool `java`), a Java Virtual Machine (JVM) and an implementation of the Java Standard Library (a.k.a. Java Class Libraries, Java Runtime Libraries).

The Java Standard Library is a specification that defines a collection of classes and interfaces that must be provided for Java programs to work. This collection is made up of many individual libraries, so it is also referred to as the Java Class Libraries. Different JDKs provide their own implementations of the Java Standard Library specification.

The Java Standard Library is also be described as a "collection of APIs". APIs are sets of public classes, interfaces, methods, and fields that are necessary for code to interact with the library.

The Java Standard Library is also described as being "a collection of classes and interfaces defined by the Java platform". Here, the Java platform refers to the complete environment for developing and running Java applications, including the aforementioned JDK and the Java programming language.

The publicly exposed parts of these classes and interfaces make up the library's API. The official term is the Java SE API (Java Platform, Standard Edition API), often called "core Java APIs".

---

# How Java Code is Executed

When Java code is written in a `.java` file, it is not directly executable by a computer. The code must first be compiled by a Java compiler into bytecode, a lower-level representation of the Java source code. A `.class` file containing the bytecode is generated during this process.

After compilation, the command-line tool `java` (Java application launcher) is used to start the JVM. The JVM interprets the bytecode and executes it on the host machine, acting as an intermediary between the Java program and the underlying operating system.

To explain with a scenario: A developer uses an IDE to write Java code. In the code, classes are created. The classes gets compiled into bytecode. Next, the java launcher is invoked, and it is told which class to run (the main class). It directs the JVM to load the specified class (main). The JVM then locates the corresponding `.class` file and runs the bytecode to find and execute the static entry point method `public static void main(String[] args)`. From there, the program can create object instances of classes defined in the code.

In short, objects are created in the program's code, running inside the JVM.

---

# JVM

When the JVM is started by the launcher, a new process is created by the operating system.

JVM manages memory (meaning it allocates and releases memory for objects and variables) and provides a runtime environment for Java programs. The memory managed by the JVM is a portion of the host machine's memory (RAM) requested from the operating system by the process. The JVM manages this memory internally, dividing it into many regions, including the often discussed "stack" (for primitive data types) and "heap" (for objects and arrays).

Java is platform-independent, but the JVM is platform-dependent. Java applications are WORA ("Write Once, Run Anywhere") as long as a compatible JVM is available on the machine. It's the virtual layer on any machine that abstracts away the underlying hardware and OS details. With JVM and bytecode, Java programs can run on any platform without modification.

Modern JVMs rely heavily on the Just-In-Time (JIT) compiler. This is a component of the JVM that improves performance by compiling Java bytecode into machine code at runtime just before execution. With the JIT compiler, the JVM uses a hybrid approach, not only interpreting the bytecode but also compiling frequently used sections into machine code for faster execution.

To go into more detail: Within the JVM there is an interpreter and a JIT compiler. The interpreter executes the bytecode line-by-line immediately without compilation to machine code. The JIT compiler runs in parallel, observing the execution. When it detects frequently used code (called "hot spots"), it compiles that code (bytecode) into optimized native machine code (specific to the CPU architecture), which the CPU can then execute directly (without the interpreter). As a result, subsequent calls to this compiled code run significantly faster than the code that needs to be interpreted.

---

# Java Standard Library

Let's say a Java program uses a class from the `java.net` package to create a network connection. When compilation happens, the `import` statement tells the compiler where to find the class definitions. It's a compile-time directive, which means there is no `import` happening at runtime. The Java compiler resolves the class names to their corresponding `.class` files, which includes the user-defined classes and Java Standard Library classes.

After compilation, the launcher directs the JVM to load the main class and execute it. When the JVM encounters references to classes from the `java.net` package, it loads it from the Java Standard Library. These classes are stored as `.class` files in the library, which is already installed on the host machine's disk as part of the JDK installation.
