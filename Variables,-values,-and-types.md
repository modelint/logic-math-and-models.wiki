These are foundational concepts that seem too obvious to be worth mentioning, yet much writing about software engineering and modeling   glides past these terms and then proceed to misuse them with ugly consequences.

We won't make that mistake. And we will be referring to variables and values in a lot of different contexts, so here we go:

#### Value

A value is a piece of information that has meaning.

For example, `3.14` is a value. You cannot update it. If you want to use `3.14159` instead, you are merely introducing a different value. `3.14` is still `3.14` and there is nothing you can do about that.

A value can be arbitrarily complex. Here are some other values:

`37.82855148737619 lat, -122.26586362122596 long`  :: GPS Coordinate

`3883 Turquoise Way, Oakland, CA 94609, USA` :: Street Address

In fact, the aggregate content (all the filled in tables) of an entire database at a given point in time is a potentially very complex value, but a single value nonetheless.

#### Variable

A variable is a named container of a value.

For example, `pi` might be the name of a variable with an assigned value of `3.14`.

We can update a variable so that it holds a different value. If we say pi = `3.14159` (feel free to substitute your favorite assignment operator such as `:=` or perhaps `pi.update(314159)`) you have assigned a different value to the `pi` variable.

#### Type

A _type_ (short for data type) defines a named set of values. You can also use the more mathy term `domain`. We usually don't since we also use that term to mean a `subject matter domain` which is another thing entirely.

For example, the type `Boolean` has two values, `true` and `false`.

Every variable is constrained by a type determining which values may be assigned to that variable.

So if we have a variable named `time to refuel` of type `Boolean`, we can assign the value `true` or the value `false` to that variable.

Futhermore, there is no such thing as an empty or unassigned variable. The values `true` and `false` are the only options since that is the assigned type.

Now, before you say, 'but my programming language let's me...' There are a whole lot of implementation mechanisms available in your favorite programming languages which are fine (well, maybe).

Here we are sticking to math, logic and implementation independent terminology which is what we use in our models. How you translate those models onto any given platform is better addressed in books like, I don't know, maybe [Models to Code](https://modelstocode.com)

Another way to think about a type is that it imposes a constraint. In our example, the `time to refuel` variable is constrained to hold only one of two values as defined by the `Boolean` type.

#### One more thing about types

A set of operations are defined on any given type. For example, you might define the `toggle` operation on the `Boolean` type to apply the logical NOT operation. So if `time to refuel` holds the value of `true`, `ttr negated = time to refuel.not()` would leave the newly assigned (and implicitly typed) `Boolean` variable `ttr negated` with the value of `false`.

Operations are type specific since `pi.not()` is undefined assuming the type of the `pi` variable is `Rational`.

One common type operation is called a _selector_. A selector operation chooses some value from a type's set.

For example the selector operation `Integer.Select 0()` yields the value `0` from the set of values defined as `Integer`.

#### Math vs. our computing reality

One other note, since we build models that must run on a computing platform, we never assume an infinite range of values. Everything in our world is finite. So a type like `Integer` will have a both a minimum and a maximum value. The choice of these two values will be platform specific to some extent and, from a platform independent perspective, defined to be a wide enough range suitable to whatever system requirements are applicable.

Futhermore, the type `Real` is never truely supported, so we stick to `Rational` instead.
