# _Welcome to Americium - learn the local language_

Come on in and take the weight off your feet, we're friendly here. Like a nice refreshing glass of integrated shrinkage cordial?

If you want to speak Americium it's expected that you'll do so with a Scalacheck accent - here's a guide to translation:

### `Arbitrary` and `Gen`

First off, _there is no `Arbitrary` analogue_. `Gen[+T]` becomes `Trials[+T]`. Easy.

### Getting a `Gen`

This is nearly always explicit (we'll come back to that wrinkle in a bit).

Instead of using the companion object `Gen`, import `Trials.api`...

* `Gen.choose` becomes `api.choose`
* `Gen.oneOf` becomes `api.alternate`
* `Gen.const` becomes `api.only`
* `Gen.delay` becomes `api.delay`
* `Gen.frequency` becomes `api.chooseWithWeights`
* `Gen.failed` becomes `api.impossible`
* `Gen.sequence` becomes `api.sequences` (Note the plural!)
* `Gen.option` becomes `<trials>.options`

***
Next topic: [Design and Implementation...](https://github.com/sageserpent-open/americium/wiki/Design-and-Implementation)