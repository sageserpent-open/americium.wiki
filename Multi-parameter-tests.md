# _Supplying independently varying test cases to a trial_

Consider this wondrous artefact:

```java
class PoorQualitySetMembershipPredicate<Element extends Comparable<Element>> {
    private final Comparable[] elements;

    public PoorQualitySetMembershipPredicate(Collection<Element> elements) {
        this.elements = elements.toArray(Comparable[]::new);
    }

    public boolean contains(Element element) {
        return 0 <= Arrays.binarySearch(elements, element);
    }
}
```

Let's test it:

```java
final Trials<ImmutableList<Long>> lists =
        Trials.api().longs().immutableLists();

final Trials<Long> longs = Trials.api().longs();

lists
        .and(longs)
        .and(lists)
        .withLimit(10)
        .supplyTo((leftHandList, additionalLongToSearchFor,
                   rightHandList) -> {
            final PoorQualitySetMembershipPredicate<Long> systemUnderTest =
                    new PoorQualitySetMembershipPredicate(ImmutableList
                                                                  .builder()
                                                                  .addAll(leftHandList)
                                                                  .add(additionalLongToSearchFor)
                                                                  .addAll(rightHandList)
                                                                  .build());

            assertThat(systemUnderTest.contains(additionalLongToSearchFor),
                       is(true));
        });
```

What we're doing here is to supply our test with a test case that is divided into three independently varying inputs - we have a left hand list of integers, a long value that we expect to find and a right hand list of integers. We surround the value we want to find by the two lists, and as these lists vary, so will the system under test - sometimes one or both of these will be empty, so we cover the cases where we are searching for a leading, trailing or singleton element too.

