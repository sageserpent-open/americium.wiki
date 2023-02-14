# _Building up Trials, supplying test cases to tests, feeding several parameters to a test execution_

Americium's API is built around the `Trials<Case>` generic interface. A trials instance supplies test case data fed to a test that takes a single test case as a parameter; the test repeatedly carries out a _trial_ of whatever it tests using varying test cases.

We say that a trials instance _supplies_ test cases to a parameterised test, each execution of the test being a trial. The type parameter of `Trials` is the type of the supplied test cases. Loosely speaking, we can think of `Trials` as being some kind of fountain of test data to start with - but as the name suggests, there is a notion of a test failing of succeeding that is important - we'll come back to this in a bit...

Let's see a simple example in JShell:-

```java
import com.sageserpent.americium.java.Trials;

final Trials<Integer> trials = Trials.api().integers(-5, 5);

trials.withLimit(10).supplyTo(System.out::println);
```

We always start with an API object that for Java folk is accessed via a static method in `com.sageserpent.americium.java.Trials` and for Scala folk is accessed via a method in the companion object for `com.sageserpent.americium.Trials` (note that the Scala flavour is the default in the package namespace, Java has to be called out explicitly).

The API objects both have a swathe of methods for getting a trials instance - we use `.integers` and supply lower and upper bounds to the test cases to supply.

Here, we've used `System.out::println` as our parameterised test. Unless our test cases have a very poor implementation to `.toString`, it is unlikely that this 'test' can fail, but it is instructive to see the output:

```
2
-5
5
4
1
-4
0
-3
-2
-1
```

So we asked for a `Trials<Integer>` to supply a range of integer test cases between -5 and 5, and it did that. Huzzah!

Looking closely, we note that there is no repetition in the supplied cases, and that one case is missing - the number 3. Now, we asked for a limit of at most 10 cases, and there are 11 integers between -5 and 5 inclusive, so that makes sense.

We always have to control the number of trials performed, and this is what `.withLimit` is for. For example:

```java
final Trials<Integer> trials = Trials.api().integers();


trials.withLimit(20).supplyTo(System.out::println);
```

That overload of `.integers` uses a default range spanning the entire domain of integer values, so this combination will churn out:

```
797772800
-1955330156
2128104420
1531869968
637157859
1806495736
279436637
1987104774
-1865757019
633033882
1503300339
203172046
273004927
-1111845053
-1367005977
-1209513608
342249173
-685852310
-832980694
-1545019583
```

There are a lot of integers, they will not repeat, so we need the limit to tell Americium that we're happy that it has tested enough or else it would have to slog through all 2^32 values. In fact, we cannot avoid the limit - the `.supplyTo` method belongs to another generic interface `SupplyToSyntax<Case>`, and we get that via the bridging call to `.withLimit`, so we're sure some limit is enforced.

Let's make the test more exciting:

```java
import static org.hamcrest.CoreMatchers.equalTo;
import static org.hamcrest.MatcherAssert.assertThat;

final Trials<Integer> trials = Trials.api().integers();

final Trials<Integer> trials = Trials.api().integers();

trials.withLimit(1000).supplyTo(x -> {
    final int xSquared = x * x;

    assertThat(xSquared / x, equalTo(x));
});
```

What happens? We see test failures, culminating in a final exception:

```
java.lang.AssertionError: 
Expected: <-46367>
     but: was <46262>
```







