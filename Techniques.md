# _Impress your friends with sleights of hand_

## Forcing lots of duplicates

Remember the `Tiers` example? There was a cliffhanger where a fault was injected, but the test still passed. Naughty.

```java
    void add(Element element) {
        final int index = Collections.binarySearch(storage, element);

        if (0 >= index) /* <<----- FAULT */ {
            storage.add(-(index + 1), element);
        } else {
            storage.add(index, element);
        }
    }
```

This is definitely a bug, so why isn't Americium exposing it?

We start by increasing the limit from 10 in the JUnit5 version of the test, and after a lot of experimentation we hit on:

```java
    @TrialsTest(trials = "testCases", casesLimit = 11000)
    void tiersShouldRetainTheLargestElements(ImmutableList<Integer> queryValues,
                                             ImmutableList<Integer> feedSequence){
...
}
```

This yields:

![](https://github.com/sageserpent-open/americium/blob/5d86a9bd622efa94b5059c4d8c68fa8c15a02a12/screenshots/TiersInJUnit5WithAVeryHighLimit.png)

Don't be fooled by the times reported for the tests - IntelliJ has a nervous breakdown while it processes the 89490 trials over all of the cycles and takes a while to recover. Fortunately all of the individual trials were quite snappy, but imagine if there was some IO involved in the test - that would take a _long_ time to run.

***
Next topic: [The competition...](https://github.com/sageserpent-open/americium/wiki/The-competition)