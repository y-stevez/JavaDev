# Java Learning Lab

A small Java 21 starter project for learning Java alongside the tutorials on
[dev.java](https://dev.java/learn/). It uses only the JDK, so you can get
started without installing Maven or Gradle.

## Requirements

- JDK 21 or newer

Check your Java version:

```sh
java --version
javac --version
```

## Run the starter

From the project directory, compile and run:

```sh
mkdir -p out
javac -d out src/main/java/dev/javadev/learning/Main.java
java -cp out dev.javadev.learning.Main
```

You should see:

```text
Welcome to Java Learning Lab!
```

## Learn and practice

Work through the matching [dev.java learning paths](https://dev.java/learn/),
then try each exercise in this project:

1. **Getting started** — [dev.java: Getting Started](https://dev.java/learn/getting-started/)
   - Change the welcome message in `Main.java`.
   - Print a short introduction about yourself.
2. **Variables and types** — [dev.java: Java Language Basics](https://dev.java/learn/language-basics/)
   - Store your name, current lesson, and number of study minutes in variables.
   - Print a sentence using those values.
3. **Conditions and loops**
   - Ask the user how many minutes they studied and print a different message
     depending on the answer.
   - Let the user enter several study sessions until they choose to stop.
4. **Methods and classes**
   - Move the study-message logic into a method.
   - Create a `StudySession` class to represent one session.
5. **Collections**
   - Keep multiple study sessions in a `List`.
   - Calculate and display the total study time.
6. **Exceptions and files**
   - Handle invalid input with a helpful message.
   - Save and load study sessions from a file.

After each exercise, compile and run the project again using the commands above.
The [dev.java tutorials](https://dev.java/learn/) provide explanations and
additional examples for each topic.
