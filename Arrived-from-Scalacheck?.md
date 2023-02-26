# _Welcome to Americium - learn the local language_

Come on in and take the weight off your feet, we're friendly here. Like a nice refreshing glass of integrated shrinkage cordial?

If you want to speak Americium it's expected that you'll do so with a Scalacheck accent - here's a guide to translation:

### `Arbitrary` and `Gen`

First off, _there is no `Arbitrary` analogue_. `Gen[+T]` becomes `Trials[+T]`. Easy.

### Getting a `Gen`

This is nearly always explicit (we'll cover auto-derivation in a bit).

Instead of using the companion object `Gen`, either import `Trials.api` or use a method defined on the `Trials[T]` instance itself...

* `Gen.choose` / `Gen.chooseNum` becomes one of `api.integers`, `api.doubles` etc, using the overloads that take lower and upper bounds.
* `Gen.double` becomes `api.doubles`, using the overload without any parameters.
* `Gen.long` becomes `api.longs`, using the overload without any parameters.
* `Gen.oneOf` becomes either `api.choose` or `api.alternate`, depending on whether you originally fed in `T` or `Gen[T]`.
* `Gen.const` becomes `api.only`
* `Gen.delay` becomes `api.delay`
* `Gen.frequency` becomes `api.chooseWithWeights`
* `Gen.failed` becomes `api.impossible`
* `Gen.sequence` becomes `api.sequences` (Note the plural!)
* `Gen.option` becomes `<trials instance>.options`
* `Gen.either` becomes `<trials instance>.or`
* `Gen.stringOf` becomes `<character trials instance>.several` (Calling `several` on a character trials will build string trials by default.)
* `Gen.stringOfN` becomes `<character trials instance>.lotsOfSize` (Calling `lotsOfSize` on a character trials will build string trials by default.)
* `Gen.listOf` becomes `<character trials instance>.lists`
* `Gen.listOfN` becomes `<character trials instance>.listsOfSize`
* `Gen.containerOf` becomes `<character trials instance>.several`
* `Gen.containerOfN` becomes `<character trials instance>.lotsOfSize`

***
Next topic: [Design and Implementation...](https://github.com/sageserpent-open/americium/wiki/Design-and-Implementation)