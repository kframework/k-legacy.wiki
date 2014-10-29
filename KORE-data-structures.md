This is a guide for developers wanting to change (not use) the KORE data structures.

The KORE data structures live in the `kore` Maven module. They are implemented in Scala. Maven compiles them automatically but if you want to make changes in your IDE, you'll have to follow these steps:

1. Install sbt: http://www.scala-sbt.org/download.html
2. `cd` into the `kore` directory and `sbt eclipse`
3. Import the project in Eclipse
4. Add the `kore` project as an Eclipse dependency for any other k projects you're working on.

If you use IntelliJ, try importing the project directly. If it doesn't work, let me know and we'll figure it out.
