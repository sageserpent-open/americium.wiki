# _What it means and how it is achieved_

We've mentioned shrinkage of test cases that fail their trials, and we know that Americium carries on trialling test cases until it settles on a maximally shrunk test case, at which point it lets the exception out, wrapped up inside a `TrialsFactoring.TrialsException`. So far, the examples of shrunk test cases look sensible enough, and they could be seen to improve when Americium is given a better budget via `.withLimit` - but what does shrinkage really mean?

There are two aspects to shrinking a test case:
1. The distance of a scalar value from some choice of a maximally shrunk value.
2. The _complexity_ of a structured test case.

An example of the distance aspect can be seen with:

```java
try {
    api().doubles().withLimit(100).supplyTo(input -> {
        double root = Math.sqrt(input);
        try {
            assertThat(Double.isNaN(root), is(false));
        } catch (Throwable throwable) {
            System.out.println(input);
            throw throwable;
        }
    });
} catch (TrialsScaffolding.TrialException exception) {
    System.out.println(exception);
}
```

We're peeking at the failing cases in the test prior to Americium throwing the final `TrialException`:

```
-6.22072333935824E113
-1.2492963789941435E38
-2.1313301431623778E35
-1.181626588304059E8
-5.741566311021205E-6
-1.7497869133732925E-6
-0.11276248501591546
-0.8728556367425091
-4.3952499026678193E-4
-0.5945304571191475
-0.37989354248067264
-0.18370135517300157
-0.43704336577454017
-0.45504779492409464
-0.14257695003843684
-0.06606418895415156
-0.9178679542056465
-0.4823881479184259
-0.23432790959158956
-0.8209343969559432
-0.09291424450381658
-0.3901123321918325
-0.8157006687637914
-0.7561323906454134
-0.7475181144951502
-0.31893962926122155
-0.11198480953733281
-0.41154337783322503
-0.3379772226230934
-0.6686613092756586
-0.008172135383722301
-0.4023934687702627
-0.48728446167481987
-0.17266411914025426
-0.8399376397557835
-0.8171839590226877
-0.20668361212243447
-0.13618310012382895
-0.36425717457059814
-0.2652698080224235
-0.2646427356169887
-0.27539248867694055
-0.27225714155092773
-0.2692113761971199
-0.2688530640094612
-0.26894263088050496
-0.730967787376657
Trial exception with underlying cause:
java.lang.AssertionError: 
Expected: is <false>
     but: was <true>
Case:
-0.730967787376657
Reproduce via Java property:
trials.recipeHash=4f99f22f62cf88861577050202d91ce6
Reproduce via Java property:
trials.recipe="[{\"FactoryInputOf\":{\"input\":0}},{\"ChoiceOf\":{\"index\":0}}]"
```
