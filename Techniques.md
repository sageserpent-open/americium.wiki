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

We can see the problem now: this is something to do with adjacent duplicates being presented to the tiers instance; the thing is, we allow the query values to vary all over the place:

```java
    private final static Trials<ImmutableList<Integer>> queryValueLists = api()
            .integers(-1000, 1000)
            .immutableLists()
            .filter(list -> !list.isEmpty());
```

So yes, Americium will eventually generated duplicates, but we need to be patient. Very patient.

Now we could simply force the issue by restricting those query values down to a small range, say -1 to 1, but even that requires the limit to be increased, and we want to have the full generality in our test and go stomping around over lots of integers.

There is a trick to encourage duplication of values in collections:

```java
    private final static Trials<ImmutableList<Integer>> queryValueLists =
            api().integers(1, 10).flatMap(size -> api()
                    .integers()
                    .immutableListsOfSize(size)
                    .flatMap(choices -> api().alternate(api().choose(choices),
                                                        api().choose(choices),
                                                        api().integers())
                                             .immutableListsOfSize(size)));
```

This works by selecting a list size with the outer flat-map, then it makes a group of choices of that many arbitrary integers; each possible choice is picked up in the inner flat-map, where an alternation picks between either two possibilities based on the same choice of values, or some arbitrary integer. The values picked from the alternation are then made into a list _specific to the choice_.

***
Next topic: [The competition...](https://github.com/sageserpent-open/americium/wiki/The-competition)