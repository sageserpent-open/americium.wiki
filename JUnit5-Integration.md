# _Going with the flow_

Americium takes a lean and mean approach; other than supplying test cases and shrinking them down, it doesn't have much to say about how we want to structure tests, what kind of assertion language to use, the best approach to sharing tests between implementations, setup and teardown and so forth.

However, JUnit is commonly used in Java development, and it is likely that your favourite IDE sports some kind of integration with it. In the JUnit5 incarnation, there is a nice `@ParameterizedTest` annotation that allows a test taking one or more parameters to be run several times against varying actual arguments. Sounds familiar?

Now, the support for parameterised testing in JUnit5 out of the box is nice, but rudimentary - either we have to supply the test cases by hand as an explicit list in code or a file, or generate them in some arbitrary manner that JUnit5 does not help with. There is no concept of test case shrinkage either - the individual tests either pass or fail, and that's it.

It does generalise test setup and teardown to work with each test run, and it looks cool though to see lots of test runs in IntelliJ though...

Not be outdone, Americium offers an _optional_ integration with JUnit5 that expresses the trials framework in a similar fashion to `@ParameterizedTest` - this includes the support for generalising setup and teardown and the funky IDE integration.

