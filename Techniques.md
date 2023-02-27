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

So yes, Americium will eventually generate duplicates, but we need to be patient. Very patient.

Now we could simply force the issue by restricting those query values down to a small range, say -1 to 1, but even that requires the limit to be increased, and we want to have the full generality in our test and go stomping around over lots of integers.

There is a trick to encourage duplication of values in collections:

```java
    private final static Trials<ImmutableList<Integer>> queryValueLists = api()
            .integers(1, 10)
            .flatMap(numberOfChoices -> api()
                    .integers(-1000, 1000)
                    .immutableListsOfSize(
                            numberOfChoices)
                    .flatMap(choices -> api()
                            .choose(choices)
                            .immutableListsOfSize(
                                    numberOfChoices)));
```

What we are doing here is to make choices of integer values in the outer flat-map sequence, then inject a _specific_ group of choices into the inner flat-map. That inner flat-map then builds a list whose elements are taken from just that group, so there is a high probability of duplication, as we are taking building a list with `size` elements out of `size` choices.

Pushing the limit up to a modest 30 yields:

![](https://github.com/sageserpent-open/americium/blob/329e894664eb183af43e48d84a5be239d6994f5a/screenshots/TiersInJUnit5WithBetterDuplicateValueGeneration.png)

That's just 69 trials to result in the optimally shrunk case, much better.

***
Next topic: [The competition...](https://github.com/sageserpent-open/americium/wiki/The-competition)