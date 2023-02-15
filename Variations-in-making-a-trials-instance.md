# _Choices, alternation, special cases_

Supplying arbitrary integers, doubles, booleans etc is all very well, but sometimes we have things like enumerations that range over a fixed number of possibilities that are all equally as important - and unknown to Americium. What do we do then?

Let's revisit our simple test from the beginning - just print out the values of an enumeration:

```java

import javax.net.ssl.SSLEngineResult;

final Trials<SSLEngineResult.Status> trials = Trials.api().choose(SSLEngineResult.Status.values());

trials.withLimit(10).supplyTo(System.out::println);

```

This passes:

```
CLOSED
OK
BUFFER_UNDERFLOW
BUFFER_OVERFLOW
```

Note how there are only four enumeration values in `SSLEngineResult.Status`, so even though we specified a limit of 10, Americium did not bother repeating the same trials.

`TrialsApi.choose` can be used with any kind of type - the idea is that we want to explicitly set out the permitted values for Americium to choose from. They are not chosen in any particular order, though - and indeed the order of the output does not match the order of declaration of the enumeration's values in this case.

There are overloads of `TrialsApi.choose` that take each choice as a separate argument, or as an array (this was used above) or as an `Iterable`.

So if we want to test a system with small primes as inputs and can't be bothered to Google for the Sieve of Eratosthenes, we simply set out our primes explicitly:

```java
Trials
        .api()
        .choose(1, 3, 5, 7, 11, 13, 17, 19, 23)
        .withLimit(10)
        .supplyTo(System.out::println);

```

How about mixing up different kinds of trials that produce the same _type_ of test case, but in different ways? Let's say we have a system under test that deals with any old integer, but we suspect that small values might be a problem, so we want to make sure we've covered a small range, say 1 to 10 while dipping in to a wider pool of numbers that might get quite large. We could just give Americium a very large limit, cross our fingers and hope that we cover 1 to 10 in the process, but there is a much better way ... alternation.

```java
import java.util.stream.Collectors;
import java.util.stream.Stream;

import static com.sageserpent.americium.java.Trials.api;

final Trials<Integer> anyOldIntegers = api().integers();

final Trials<Integer> veryImportantIntegers = api().choose(Stream
                                                                   .iterate(
                                                                           1,
                                                                           x -> 1 +
                                                                                x)
                                                                   .limit(10)
                                                                   .collect(
                                                                           Collectors.toList()));

final Trials<Integer> trials =
        api().alternate(anyOldIntegers, veryImportantIntegers);

trials.withLimit(20).supplyTo(System.out::println);
``` 

This yields:

```
7
-1955330156
4
1531869968
3
1806495736
5
1987104774
1840758034
8
2
203172046
1
-1111845053
1658077352
10
6
-685852310
-1423277862
9
```

See how the important numbers from 1 to 10 were all covered, but we had some general ones thrown in.


Suppose we want to mix up different approaches to manufacturing test cases? We might want to feed some random strings into our test, but throw in some special case that absolutely has to be tested.

