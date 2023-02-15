# _Collections, mapping, filtering, flat-mapping and recursion_

It's great to be able to call on `TrialsApi` to provide canned trials of integers, longs, doubles, strings and Booleans; even better that we can supply our own choices of test cases to draw on, and mix between them as well as throwing in a special case. However, tests frequently require much more complex test cases that might be a fully configured system under test, perhaps interacting with some complex query or plan of interactions. If so, how do we make such a complex test cases?

We have four possibilities:

1. Make a trials of collections out of one (or several) trials of a base element type.
2. Transform from a trials of one type to a trials of another - mapping.
3. Combine the test cases of several trials together to make a trials of a type assembled from the individual cases - flat-mapping.
4. Filtering out test cases we don't want.

## Collections

Let's test reducing a stream of integers by summation - surely we would expect positive integers to sum to a non-negative value?

```java
import static com.sageserpent.americium.java.Trials.api;
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.greaterThanOrEqualTo;

final Trials<ImmutableList<Integer>> lists = api().integers(1, Integer.MAX_VALUE).immutableLists();

lists.withLimit(100).supplyTo(list -> {
    assertThat(list.stream().reduce(Integer::sum).orElse(0), greaterThanOrEqualTo(0));
});
```

Um, no:

```
java.lang.AssertionError: 
Expected: a value equal to or greater than <0>
     but: <-2117575447> was less than <0>
lists.withLimit(100).supplyTo(list -> {
    assertThat(list.stream().reduce(Integer::sum).orElse(0), greaterThanOrEqualTo(0));
})

Case:
[1013174718, 1164217131]
```

Anyway, we called `Trials.immutableLists` on our `Trials<Integer>` and got a `Trials<ImmutableList<Integer>>`. This yields test cases that are lists of varying size from empty and singleton lists to very large ones indeed that are populated with elements drawn from the original trials instance.

There are other such methods available - `.immutableSets`, `.immutableSortedSets`, `.immutableMaps`, `.immutableSortedMaps` and for the those who require the ultimate in custom collections, `.collections`.

There is also a nice method `TrialsApi.immutableLists`:

```java
final Trials<ImmutableList<Integer>> lists = api().immutableLists(List.of(
        api().choose(0, 1, 2),
        api().choose(-1, -2),
        api().only(99)));

lists.withLimit(10).supplyTo(System.out::println);
```

You'll get the idea:

```
[0, -1, 99]
[1, -1, 99]
[2, -1, 99]
[1, -2, 99]
[0, -2, 99]
[2, -2, 99]
```

Observe how Americium works its way through the Cartesian product of the various contributions from the underlying trials. Again, there is a `TrialsApi.collections` for those who need customised collections.

## Mapping

Let's revisit the example from the previous topic:

```java
final Trials<Integer> evens = api().integers(0, 19).map(x -> 2 * x);

final Trials<Integer> odds = api().integers(0, 19).map(x -> 1 + 2 * x);

final Trials<Integer> trials =
        api().alternateWithWeights(Map.entry(1, evens), Map.entry(2, odds));


trials.withLimit(10).supplyTo(System.out::println);
```

This gives us:

```
18
3
33
19
31
36
37
30
21
1
```

Again, the odd numbers occur roughly twice as often as the even numbers. See how we have used `.map` to transform the result of `.integers` into two completely distinct trials instances - one generating even numbers and the other odd numbers.

We could also transform the type if needs be:

```java
final Trials<String> asteriskRuns =
        api().choose(1, 2, 6, 9).map(repeats -> {
            final StringBuffer buffer = new StringBuffer();

            int countDown = repeats;

            while (0 < countDown--) {
                buffer.append('*');
            }

            return buffer.toString();
        });


asteriskRuns.withLimit(10).supplyTo(System.out::println);
```

Yielding:

```
*********
******
*
**
```

## Flat-mapping

Let's lists of strings where there must be at least 1 string item and at most 10:

```java
final Trials<ImmutableList<String>> stringLists = api()
        .integers(1, 10)
        .flatMap(api().strings()::immutableListsOfSize); 

stringLists.withLimit(10).supplyTo(System.out::println);
```
See how we take the output from one trials, the `api.integers(1, 10)` and use it as a length constraint on the specification of another trials instance that yields lists. We do this via a method reference, `api().strings()::immutableListsOfSize` that implicitly takes the length - we could also have written `length -> api().strings().immutableListsOfSize(length)`.

We can go crazy and nest flat-maps:

```java
final Trials<ImmutableList<String>> filenameLists = api()
        .integers(1, 10)
        .flatMap(api()
                         .choose("FilenameOne",
                                 "FilenameTwo",
                                 "FilenameThree")
                         .flatMap(stem -> api()
                                 .choose("Huey",
                                         "Duey",
                                         "Louie")
                                 .map(suffix -> stem + "." +
                                                suffix))::immutableListsOfSize);

filenameLists.withLimit(5).supplyTo(System.out::println);
```

We get this:

```
[FilenameOne.Duey, FilenameTwo.Louie, FilenameThree.Duey, FilenameTwo.Huey, FilenameOne.Huey, FilenameTwo.Duey, FilenameThree.Huey]
[FilenameTwo.Huey, FilenameOne.Duey, FilenameTwo.Huey, FilenameTwo.Huey, FilenameTwo.Duey, FilenameThree.Duey, FilenameOne.Huey, FilenameTwo.Huey]
[FilenameThree.Louie, FilenameThree.Louie, FilenameTwo.Duey, FilenameThree.Louie, FilenameOne.Duey, FilenameTwo.Huey]
[FilenameOne.Huey, FilenameOne.Duey, FilenameOne.Huey, FilenameThree.Duey]
[FilenameThree.Duey, FilenameThree.Huey, FilenameTwo.Louie, FilenameOne.Huey, FilenameThree.Louie, FilenameOne.Duey]
```

The idea is to make a processing chain of trials, where the output from the preceding trials can be used to control or contribute to the succeeding trials; the end result is a trials of the same type as the last, most nested trials instance in the flat-map sequence.

Look carefully and see that the size parameter from the outer flat-mapping is used to control the trials made by `.immutableListsOfSize`, whereas the stem parameter from the inner flat-mapping contributes directly to the synthesis of a string inside a mapping.

Typically, the last entry in the chain only needs a call to `.map` to make the final trials instance, but this is not a hard-and-fast rule.

