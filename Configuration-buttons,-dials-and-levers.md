# _Case limit strategies, seeding, complexity, controlling shrinking_

Remember that test that failed with strings ending in "are" from the previous topic? Let's mess around and have the test fail if "are" comes anywhere in the string - but again, we stick with allowing just plain "are" by itself:

```java
try {
    final String suffix = "are";

    final int suffixLength = suffix.length();

    api().characters('a', 'z').collections(Builder::stringBuilder).filter(caze -> caze.length() >
                                                                                  suffixLength).withLimit(20000).supplyTo(input -> {
        try {
            assertThat(input, not(containsString(suffix)));
        } catch (Throwable throwable) {
            System.out.println(input);
            throw throwable;
        }
    });
} catch (TrialsScaffolding.TrialException exception) {
    System.out.println(exception);
}
```

This test drags on for a **long** time, and yields:

```
ared
arew
gare
qare
tare
pare
arev
area
arem
arec
care
iare
eare
jare
aret
bare
arei
ares
hare
areo
arex
arek
sare
areb
aren
uare
ware
fare
Trial exception with underlying cause:
java.lang.AssertionError: 
Expected: not a string containing "are"
     but: was "fare"
```

We've lost "rare" and ended up with "fare", which is a good enough trade. What a long time that test took to run, though. Maybe this was connected to using a limit of 20000 - perhaps that was too much? We could mess around with the limit and see if we can still get a shrunk failing test case in a reasonable amount of time, but suppose we start with a time budget in mind - we'll wait 5 seconds for a failure to be found and no more, we're busy people, time is money, gotta hustle, get out of the road:

```java
try {
    final String suffix = "are";

    final int suffixLength = suffix.length();

    api()
            .characters('a', 'z')
            .collections(Builder::stringBuilder)
            .filter(caze -> caze.length() >
                            suffixLength)
            .withStrategy(cycle -> CasesLimitStrategy.timed(
                    Duration.ofSeconds(5)))
            .supplyTo(input -> {
                try {
                    assertThat(input, not(containsString(suffix)));
                } catch (Throwable throwable) {
                    System.out.println(input);
                    throw throwable;
                }
            });
} catch (TrialsScaffolding.TrialException exception) {
    System.out.println(exception);
}
```

This results in:

```
ared
arew
gare
Trial exception with underlying cause:
java.lang.AssertionError: 
Expected: not a string containing "are"
     but: was "gare"
```

From the point of view of the test case being shrunk, this is just as good as the previous offering, but took a lot less time.

Now, if we actually time this test, it still takes longer than 5 seconds to run - so what's going on?

Let's peek some more at the progress by modifying what's passed to `.withStrategy`:

```java
final Instant startTime = Instant.now();

try {
    final String suffix = "are";

    final int suffixLength = suffix.length();

    api()
            .characters('a', 'z')
            .collections(Builder::stringBuilder)
            .filter(caze -> caze.length() >
                            suffixLength)
            .withStrategy(cycle -> {
                final Instant rightNow = Instant.now();

                System.out.format("Elapsed time in seconds: %s, number of previous cycles:  %s\n",
                                  Duration
                                          .between(startTime, rightNow)
                                          .getSeconds(),
                                  cycle.numberOfPreviousCycles());

                return CasesLimitStrategy.timed(
                        Duration.ofSeconds(5));
            })
            .supplyTo(input -> {
                try {
                    assertThat(input, not(containsString(suffix)));
                } catch (Throwable throwable) {
                    System.out.println(input);
                    throw throwable;
                }
            });
} catch (TrialsScaffolding.TrialException exception) {
    final Instant rightNow = Instant.now();

    System.out.format("Total elapsed time in seconds: %s\n",
                      Duration
                              .between(startTime, rightNow)
                              .getSeconds());
    System.out.println(exception);
}
```

We can see elapsed times:

```
Elapsed time in seconds: 0, number of previous cycles:  0
ared
Elapsed time in seconds: 4, number of previous cycles:  1
arew
Elapsed time in seconds: 5, number of previous cycles:  2
gare
Elapsed time in seconds: 6, number of previous cycles:  3
Elapsed time in seconds: 11, number of previous cycles:  4
Total elapsed time in seconds: 16
Trial exception with underlying cause:
java.lang.AssertionError: 
Expected: not a string containing "are"
     but: was "gare"
```

Aha! So Americium works in cycles - the strategy's time limit is applied to each cycle. The first cycle is the default one, if no failing trial is encountered then that's it. Otherwise Americium starts shrinking; each succeeding cycle represents an attempt by Americium to produce a failing trial at a new level of shrinkage - we see above that in this case all but the last one yielded a failure.


