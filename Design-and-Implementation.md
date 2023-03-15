# _Yes, do pay attention to the man behind the curtain_

Congratulations, you have reached the final topic - by now you are a seasoned expert in the practice of the Americium way.

May you design by contract, and all your preconditions be met - that is your invariant.

Perhaps you'd like to work on this project yourself? Let's have a chat about what's going on under the hood...

## Building, Directory Layout, Releases

Americium is built as an SBT project, using cross-platform support to target Scala 2.13 and Scala 3. The `sbt-release` plugin is used to publish a library JAR to Sonatype, using a manual release process. As mentioned in [`build.sbt`](https://github.com/sageserpent-open/americium/blob/aab8e67bb2404f4eaadac5adf8d2303c59f7e38c/build.sbt#L32), the support for cross-building from `sbt-release` is disabled; SBT's built-in cross-building is used instead.

Sources are organised in typical Maven / SBT directory roots - thus published code sits in `./src/main/scala` for cross-platform shared Scala sources, `./src/main/scala-2.13` for sources specific to Scala 2.13, `./src/main/scala-3`for sources specific to Scala 3 and `./src/main/java` for Java code.

There is a similar hierarchy under `.src/test`.

Packages are fairly sparse, we have:

* `com.sageserpent.americium` (Scala client APIs, API implementations and their tests.)
* `com.sageserpent.americium.java` (Java client APIs, forwarding implementations, annotations, JUnit integration and some additional tests specific to the Java client APIs.)
* `com.sageserpent.americium.examples` (Example tests showing use of the Scala client APIs.)
* `com.sageserpent.americium.java.examples` (Example tests showing use of the Java client APIs).
* `com.sageserpent.americium.generation` (Low level support for test case generation).

**NOTE:** there is an asymmetry in that the Scala client APIs do not have a `.scala` sub-package, they were for historical reasons taken to be default as they were implemented first.

**NOTE:** sources in the `.java` sub-package may be written in Java or Scala, even though they target Java clients.

Releases are made manually off branch `master` and after each release is published to Sonatype, the branch `checkTheLibrary` takes a merge *from* `master`, deleting all non-test sources in the merge and updating its version of `built.sbt` to reference the published version of Americium. This allows the same test suite to be used to validate the published artefacts. Branch `checkTheLibrary` should *never* be merged back into `master`, as that would delete all of the non-test sources - it plays constant catch-up with `master` instead.



