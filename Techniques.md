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

## Using Complexity when building `Trials`

Here'a a model of a group of participants, extended to allow subgroups to be made members of groups too. Typical corporate distribution list stuff.

```java
public class Group {
    private final String name;

    private final List<Either<Group, String>> members;

    public Group(String name, List<Either<Group, String>> members) {
        this.name = name;
        this.members = members;
    }

    public void checkUniquenessOfNames() {
        gatherNamesInto(new HashSet<>());
    }

    void gatherNamesInto(Set<String> gatheredNames) {
        Preconditions.checkState(gatheredNames.add(name));

        members.forEach(either -> either.bipeek(
                group -> group.gatherNamesInto(gatheredNames),
                participant -> {
                    Preconditions.checkState(gatheredNames.add(participant));
                }));
    }

    public int maximumDepth() {
        return 1 + members
                .stream()
                .map(either -> either.fold(Group::maximumDepth,
                                           unused -> 0))
                .reduce(0, Integer::max);
    }

    @Override
    public String toString() {
        return String.format("Group: %s, maximum depth: %d, members: (%s)",
                             name,
                             maximumDepth(),
                             members
                                     .stream()
                                     .map(either -> either.fold(Group::toString,
                                                                Function.identity()))
                                     .collect(Collectors.toList()));
    }
}
```

When we test over instances of `Group`, we want to build up some decent structure for our test cases, so some kind of recursive formulation comes to mind. All very well, except that we expect the groups and participants that are direct or indirect members of our top-level group to have unique names. How do we ensure this when names are presumably chosen arbitrarily?

A neat trick is to tap into the complexity measure of the trial being built up - when we build up a complex data structure via flat-mapping, each contribution to the overall structure adds another degree of complexity. So if we keep track of each the complexity as the trial is being built up, we will get a unique complexity value for each new piece added into the overall test case.

We do this using `TrialsApi.complexities` - this snoops inside Americium's implementation and yields the level of complexity reached at some point in a trials formulation:

```java
```

***
Next topic: [The competition...](https://github.com/sageserpent-open/americium/wiki/The-competition)