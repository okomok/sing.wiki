
# design-guidelines

Description of `sing` design guidelines




## The Beginning of Metaprogramming in Scala

* [MetaScala]
    * `Yrecursion` option proposal
* [Michid's Weblog]
* [Scala Type Level Programming] @kmizu (in Japanese)
* [Apocalisp]
    * incidentally suggests singmethod




## Definitions

Caution: These terms are, for now, private at all.



### Metatype

A _metatype_ is a subtype of `sing.Any`:

```scala

    package sing
    sealed abstract class Boolean extends sing.Any { ...

```

This represents a type in the compile-time world.
The reason why `sing.Any` is needed will be described later.


### Metamethod

A _metamethod_ is a type or a type-constructor which takes metatypes.
A form of abstract metamethod is something like:

```scala

    type not <: sing.Boolean // no parameters
    type equal[that <: sing.Boolean] <: sing.Boolean // one parameter

```

You can override a metamethod:

```scala

    override type not = ...
    override type equal[that <: sing.Boolean] = ...

```

`override` modifier is optional. Note that you cannot *re*-override a metamethod.

You can invoke metamethod by `#`:

```scala

    type foo[b <: sing.Boolean, c <: sing.Boolean] = b#equal[c]

```

We can say a metamothod with no parameters a _metavalue_.
Though Scala doesn't offer `val` for the compile-time world,
you can regard a metavalue as `lazy val`; _metamethod_ invocation is memoized.


### Metadependent

When a metamethod invocation depends on enclosing metamethod parameters, we say "it is _metadependent_":

```scala

    class foo[b <: sing.Boolean] {
        type bar = b#not
    }

```

`bar` is metadependent.

```scala

    class wow[b <: sing.Boolean] {
        type buz = sing.`true`#not
    }

```

`buz` is not metadependent.


### Singmethod

A _singmethod_ is an identifier which can be used as both metamethod and polymorphic-method.
The polymorphic-method shall return a type which is the same as metamethod invocation:

```scala

     def foo[b <: sing.Boolean, c <: sing.Boolean](b: b, c: c): foo[b, c] = b.equal(c)
    type foo[b <: sing.Boolean, c <: sing.Boolean] = b#equal[c]

```

Now `foo` invokes `equal`, which is a singmethod, too.

You might call a singmethod with no paramters a _singvalue_.




## No Compile-Time Generics

Assume you are making `if` statement in the compile-time world.
First, you might describe it in the runtime world:

```scala

    def myIf[T](b: scala.Boolean, _then: => T, _else: => T): T

```

This is a polymorphic-method(aka generics).
Second, you might port it into the compile-time world.
(Ignore by-name parameters for now.):

```scala

    type metaIf[T, b <: sing.Boolean, _then <: T, _else <: T] <: T // ???

```

This is considered as generics in the compile-time world.

Unfortunately, trivial unit-tests reveal this doesn't work at all.
Any form of compile-time generics seems not to work.

Now we have to go back to the start.
Imagine you live in a world which has neither generics nor by-name parameters.
That's good old Java:

```scala

    trait MyFunction0 {
        def apply: scala.Any
    }

    def myIf(b: scala.Boolean, _then: MyFunction0, _else: MyFunction0): MyFunction0

```

We replace by-name parameters with `MyFunction0`.
It is useful in nested `if` statements to return `MyFunction0`.

Let's port it into the compile-time world:

```scala

    package sing

    trait Function0 extends sing.Any {
        type apply <: sing.Any
    }

    type `if`[b <: sing.Boolean, _then: sing.Function0, _else: sing.Function0] <: sing.Function0

```

Well done.




## sing.Any


### Compile-Time asInstanceOf

Without compile-time generics, we need a way to downcast, that is,
`asInstanceOf` for the compile-time world. `sing.Any` offers the way:


```scala

    package sing

    trait Any {
        type asBoolean <: sing.Boolean
        type asFunction0 <: sing.Function0
        // ...
    }

    sealed abstract class `true` extends sing.Boolean {
        type asBoolean = `true`
        // ...
    }

```

Though compile-time `isInstanceOf` is feasible,
it has not been implemented yet.


### Compile-Time this-Reference

You have to initialize compile-time `this` reference by yourself.
It is called `self` in `sing`.

```scala

    package sing

    trait Any {
        type self <: Any
        // ...
    }

    sealed abstract class `true` extends sing.Boolean {
        type self = `true`
        // ...
    }

```




## Primitives

As Scala doesn't have any compile-time primitive types, we must implement from scratch.
`sing` offers the following metatypes:

* `Boolean`
* `Nat` (Natural numbers)
* `Unit`
* `FunctionN`
* `TupleN`


`sing.nat.peano` and `sing.nat.dense` implements `Nat`.
The former is good at small numbers, the latter at large numbers.




## Singleton Types

`sing` is built upon singmethods, which emulate singleton-type system;
Return types of methods vary depending on the expression.

```scala

    def myAssert(a: sing.`true`) = ()

    def testsingity {
        import sing.nat.peano.Literal._
        val i: _3 = _3
        val j: _5#minus[_2] = _5.minus(_2)
        myAssert(i.equal(j)) // compile-time check
    }

```

The object `_3` has its own type `_3`(the same name).
`i.equal(j)` too has its own type(unspecified).
In non-metadependent context, the compiler reveals it to the type `true`.
Singleton-type system guarantees only one object has `true` type.
That's why a runtime check is unneeded.

Singleton-type system provides a good subset of dependent-type system,
which is not fully supported by the scalac yet.
Though the scalac provides the singleton-type as `_3.type`,
the suffix might behave slightly weird and seem to cumbersome.

For further reading, see [HList in Haskell](http://homepages.cwi.nl/~ralf/HList/)
or [Lightweight Dependent-type Programming](http://okmij.org/ftp/Computation/lightweight-dependent-typing.html).




## Crossing Boundary


### unsing

Any `sing` thing can escape from the `sing` world by using `sing.Any.unsing`:

```scala

    import sing.nat.peano.Literal._

    def testUnsing {
        val i: scala.Int = _3.times(_2).unsing
        assertEquals(6, i)
    }

```


### Boxing

A normal type requires a conversion into `sing` world by using `sing.Box`:

```scala

    def testBox {
        val j = sing.Tuple2(sing.Box(2), sing.Box(3))
        assertEquals(3, j._2.unsing)
    }

```

Unfortunately no auto-boxing are provided.


### Lifting

As boxing is cumbersome, several short-cuts are offered:

```scala

    def testLift {
        val j = sing.Tuple(2, 3) // == Tuple2(Box(2), Box(3))
        val xs = 3 #:: 4 #:: 5 #:: sing.Nil // == Box(3) :: Box(4) :: Box(5) :: Nil
        val y = xs.foldLeft(j._1, sing.Function((y: Int, x: Int) => y + x))
        assertEquals(2+3+4+5, y.unsing)
    }

```




## Heterogeneous List

Any `sing` data structure is heterogeneous; concrete types are preserved.
For an example, look into `sing.List`:

```scala

    import sing.nat.peano.Literal._

    object add2 extends sing.Function1 {
        override type self = add2.type
        override  def apply[x <: sing.Any](x: x): apply[x] = x.asNat plus _2
        override type apply[x <: sing.Any] = x#asNat#plus[_2]
    }

    def testTrivial {
        val xs = _3 :: _4 :: _5 :: _6 :: sing.Nil
        val u = xs.map(add2) // returns a view
        assertEquals(5 :: 6 :: 7 :: 8 :: Nil, u.unsing)
        locally {
            import sing.::
            val v: _5 :: _6 :: _7 :: _8 :: sing.Nil = u.force
        }
    }

```

Because it is unknown how to implement the `sing` lambda,
you have to write down `sing.FunctionN` implementation one by one.

Notice `sing.List` methods return views.
`force` turns a view into a __canonical__ form.

Unlike [MetaScala], `sing` doesn't make use of `implicit`.
In general, `implicit` is not __composable__. You can't build a large method from small methods.




## Computational Model

The compile-time programming in Scala is (as far as I know):

* Pure(no-side effects) object-oriented. (Have you ever seen such a language?)
* Actual parameters are fully evaluated before passed to a metamethod.
* Type equality(that is, compile-time `eq`) is infeasible.
* The compiler implicitly adds `asXXX` for return types of non-metadependent metamethod.
* Memoized.

Fibonacci numbers:

```scala

    type fibonacci[n <: sing.Nat] = sing.`if`[n#lt[_2], sing.const0[n], FibElse[n]]#apply#asNat

    trait FibElse[n <: sing.Nat] extends sing.Function0 {
        type self = FibElse[n]
        override type apply = fibonacci[n#decrement]#plus[fibonacci[n#decrement#decrement]]
    }

```

This works in `O(n)`, but:

```scala

    type fibonacci[n <: sing.Nat] = sing.`if`[n#lt[_2], sing.const0[n], FibElse[n]]#apply#asNat

    trait FibElse[n <: sing.Nat] extends sing.Function0 {
        type self = FibElse[n]
        override type apply = fibonacci[n#minus[_1]]#plus[fibonacci[n#decrement#decrement]]
    }

```

This is `O(n^2)`, for `n#minus[_1]` escapes memoization.
See [C++ Template Metaprogramming] APPENDIX C.3.1 if you are a C++ programmer.

By the way, for some reason:

```scala

    class wow {
        type f = fibonacci[_10]
        type g = fibonacci[_10]
    }

```

This `fibonacci[_10]` is evaluated twice. metadependent-ness might concern it.




## Defects


### User-Defined Metatypes

Compile-time `asInstanceOf` are implemented by `sing.Any.asXXX`.
As a result, it is impossible for users to define a new metatype.
Users must make full use of `sing.TupleN` and `sing.map`.


### Assertion

How to implement compile-time assertion is not known.
You can use in non-metadependent context `sing.free.assert`, which is the same as `myAssert`, though.


### Type-Safety

The compiler doesn't warn for an illegal invocation of `sing.Any.asXXX`,
which returns something like `Nothing` type. That's why type-safety is weakened.
(This would be fixed if compile-time assertion were feasible.)




## Pitfalls


### Structural Complexity of Metamethod arguments

See [C++ Template Metaprogramming] APPENDIX C.3.7.
Compilation speed is strongly influenced by the complexity of metamethod expression structure.
`isGround` at nsc/symtab/Types.scala seems a bottle neck.


### Class In Class

```scala

    class Outer[m <: sing.Nat](m: m) {
        type apply[n <: sing.Nat] = ...

        case class Inner[n <: sing.Nat](n: n) extends sing.Function0 {
            type self = Inner[n]
            override type apply = ...
            // ...
        }
    }

```

This form possibly makes compilation slower.
`equals` at nsc/symtab/Names.scala seems a bottle neck.
Prefer class in `object`.


### case class is OK.

`case` doesn't effect on compilation time.
You can easily implement singmethods thanks to case classes.


### Metamethod in metatype shall be abstract

```scala

    trait MyMetatype extends sing.Any {
        type foo <: sing.Nat
        type bar = foo#plus[foo] // !!?
    }

```

`bar` possibly crashes the compiler in call-site. (No minimal condition are known yet.)
Define intermediate classes for default metamethod implementation; as Java does in `AstractXXX` classes.



## Links

* [Browse Source]
* [Browse Test Source]
* [The Scala Programming Language]


Shunsuke Sogame <<okomok@gmail.com>>




[MIT License]: http://www.opensource.org/licenses/mit-license.php "MIT License"
[Browse Source]: http://github.com/okomok/sing/tree/master/src/main/scala "Browse Source"
[Browse Test Source]: http://github.com/okomok/sing/tree/master/src/test/scala "Browse Test Source"
[The Scala Programming Language]: http://www.scala-lang.org/ "The Scala Programming Language"
[PEG]: http://en.wikipedia.org/wiki/Parsing_expression_grammar "PEG"
[MetaScala]: http://www.assembla.com/wiki/show/metascala "MetaScala"
[Michid's Weblog]: http://michid.wordpress.com/ "Michid's Weblog"
[Apocalisp]: http://apocalisp.wordpress.com/ "Apocalisp"
[Boost.Fusion]: http://www.boost.org/doc/libs/release/libs/fusion/ "Boost.Fusion"
[scala.react]: http://lamp.epfl.ch/~imaier/ "scala.react"
[Reactive Extensions]: http://msdn.microsoft.com/en-us/devlabs/ee794896.aspx "Reactive Extensions"
[scala.Responder]: http://scala.sygneca.com/libs/responder "scala.Responder"
[scala.collection.Traversable]: http://www.scala-lang.org/archives/downloads/distrib/files/nightly/docs/library/scala/collection/Traversable.html "scala.collection.Traversable"
[scala-arm]: http://github.com/jsuereth/scala-arm "scala-arm"
[ARM in Java]: http://www.infoq.com/news/2010/08/arm-blocks "Automatic Resource Management in Java"
[Scala Type Level Programming]: http://d.hatena.ne.jp/kmizushima/20090418/1240072077 "Scalaで型レベルプログラミング"
[C++ Template Metaprogramming]:http://www.amazon.com/Template-Metaprogramming-Concepts-Techniques-Beyond/dp/0321227255 "C++ Template Metaprogramming"
