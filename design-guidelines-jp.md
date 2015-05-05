
# design-guidelines-jp

`sing`について説明したページです。




## Metaprogramming in Scala のハジマリ

* [MetaScala]
    * `Yrecursion`オプションの提案
* [Michid's Weblog]
* [Scalaで型レベルプログラミング] @kmizu
* [Apocalisp]
    * _singmethod_ の示唆




## 用語の定義

これらは俺様用語であり、他所では通じない場合があります。


### Kind

しばしば、型の型は _kind_ と呼ばれますが、`sing`では`sing.Any`の subtype を _kind_ と定義します。

```scala
    package sing
    trait Boolean extends sing.Any { ...
```

これが型レベルの世界の型になります。`sing.Any`がわざわざ必要な理由は後述。


### Typemethod

_Typemethod_ とは、型、あるいは kind を引数とする型コンストラクタです。

_Abstract_ typemethod のカタチはこうなります:

```scala
    type not <: sing.Boolean // 引数なし
    type equal[that <: sing.Boolean] <: sing.Boolean // 引数一個
```

Typemethod を override するにはこうします:

```scala
    override type not = ...
    override type equal[that <: sing.Boolean] = ...
```

`override`は無くても結構です。Typemethod は、再`override`できないことに注意。

Typemethod の呼び出しには、`#`を使います:

```scala
    type foo[b <: sing.Boolean, c <: sing.Boolean] = b#equal[c]
```

Typemethod の呼び出しはメモ化されます。



### Concrete Invocation

Typemethod の呼び出しが、それを取り囲む型引数に(公式な用語としては _abstract-type_ に)依存していない場合、その呼び出しは
_concrete_ である、と言います。

```scala
    class X[b <: sing.Boolean] {
        type bar = `true`#not
    }
```

`` `true`#not ``は型引数を使用していないため concrete invocation です。Concrete invocation
は(たとえ bar を呼び出さなくても)前もって計算されます。そしてそれは 上述した通り、メモ化されます。


### Termmethod

型引数が kind により upper-bound された polymorphic-method を _termmethod_ と言います。

```scala
    def foo[x <: sing.Boolean](x: x) = ...
```

コーディングスタイルとして、型と項に同じ名前を使います。`sing`は型と項が一対一に対応するように作られています。



### Singmethod

Polymorphic-method としても typemethod としても利用できる名前を、_singmethod_ と言います。
Termmethod が返す項の型は、対応する typemethod 呼び出しの型に一致してなくてはいけません。

```scala
     def foo[b <: sing.Boolean, c <: sing.Boolean](b: b, c: c): foo[b, c] = b.equal(c)
    type foo[b <: sing.Boolean, c <: sing.Boolean] = b#equal[c]
```



## Kind Generalization は無い

型レベルの世界の`if`を作ることを考えます。まずフツーの世界で考えます。

```scala
    def myIf[T](b: scala.Boolean, _then: => T, _else: => T): T
```

これは polymorphic-method(いわゆる generics)です。
これを型レベルの世界に移植します。By-name 引数はひとまず無視して、

```scala
    type metaIf[T, b <: sing.Boolean, _then <: T, _else <: T] <: T // ???
```

これは、型レベルの世界の generics であると考えられます。しかし、これはうまく動きません。
型レベルの世界の generics はどんな形式であれ、うまく動かないようです。([SI-3443](https://issues.scala-lang.org/browse/SI-3443 "SI-3443") を参照)

仕方ないので、generics も by-name 引数もない世界(つまり、昔の Java)で`if`を考えます。
フツーの世界:

```scala
    trait MyFuntion0 {
        def apply: scala.Any
    }

    def myIf(b: scala.Boolean, _then: MyFunction0, _else: MyFunction0): MyFunction0
```

By-name 引数の代わりに、`MyFunction0`で代用します。戻り値型が`MyFunction0`なのは、`if`をネストする時に便利だからです。
さて、これを型レベルの世界に移植すると、

```scala
    package sing

    trait Function0 extends sing.Any {
        type apply <: sing.Any
    }

    type `if`[b <: sing.Boolean, _then: sing.Function0, _else: sing.Function0] <: sing.Function0
```

これで問題なくなりました。


## `sing.Any`


### 型レベル`asInstanceOf`

型レベルの generics が無いので、いわゆるダウンキャスト･･･つまり型レベルの`asInstanceOf`が必要です。
しかし`asInstanceOf`はそもそも generics です！ 

`sing.Any`が痛々しいトリックにより`asInstanceOf`を実現します:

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

型レベルの`isInstanceOf`は`sing.Any.is`として実験的に実装されています。


### 型レベル`this`

標準に`this.type`がありますが、型推論が`sing`が期待するようにならないので、こちらも自前で用意します。
`self`という名前になっています:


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



## 基本的な道具

`sing`は Scala の基本的な型のいくつかを型レベルに移植して提供します:

* `Boolean`
* `Nat` (自然数型)
* `Unit`
* `FunctionN`
* `TupleN`
* などなど･･･

`Nat`の実装として、`sing.nat.peano`と`sing.nat.dense`の二つが用意されています。
前者は小さな数字、後者は大きな数字が得意です。




## Singleton Types

`sing`で提供される機能はほとんど全部、singmethod になっています。それは
_Singleton_ 型システムをエミュレートするものです。
項の計算と共に、型も変化してゆきます:

```scala
    def myAssert(a: sing.`true`) = ()

    def testsingity {
        import sing.nat.peano.Literal._
        val i: _3 = _3
        val j: _5#minus[_2] = _5.minus(_2)
        myAssert(i.equal(j)) // type-level check
    }
```

項`_3`はそれ専用の型`_3`(同じ名前です)を持ちます。`i.equal(j)`もまた専用の型を持ちます。Concrete invocation `_5#minus[_2]` がそれを`true`に展開します。
Singleton 型システムは `true`型を持つのはただ一つの項であることを保障します。そういうわけで実行時のチェックは不要になります。

Singleton 型システムについての詳細は 

* [HList in Haskell](http://homepages.cwi.nl/%7Eralf/HList/)
* [Lightweight Dependent-type Programming](http://okmij.org/ftp/Computation/lightweight-dependent-typing.html)

をご覧ください。


## フツーの世界との対話


### `unsing`

`sing.Any.unsing`によって`sing`の世界からフツーの世界へ抜け出すことができます:

```scala
    import sing.nat.peano.Literal._

    def testUnsing {
        val i: scala.Int = _3.times(_2).unsing
        assertEquals(6, i)
    }
```


### Boxing

フツーの型は、`sing`の世界で使うために `sing.Box`を使って変換しないといけません:

```scala
    def testBox {
        val j = sing.Tuple2(sing.Box(2), sing.Box(3))
        assertEquals(3, j._2.unsing)
    }
```

残念ながら _auto-boxing_ はありません。


### Lifting

Boxing は面倒なので、いくつかのショートカットがあります:

```scala
    def testLift {
        val j = sing.Tuple(2, 3) // == Tuple2(Box(2), Box(3))
        val xs = 3 #:: 4 #:: 5 #:: sing.Nil // == Box(3) :: Box(4) :: Box(5) :: Nil
        val y = xs.foldLeft(j._1, sing.Function((y: Int, x: Int) => y + x))
        assertEquals(2+3+4+5, y.unsing)
    }
```




## Heterogeneous List

`sing`のデータ構造は全て _heterogeneous_ です。型はそのまま保存されます。
例として`sing.List`を使ってみます:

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

`add2`のような`sing.FunctionN`の実装を on-the-fly で作ること(つまり`sing`なlambda)は出来ないので、いちいち定義しないといけません。

`sing.List`の singmethod は _view_ を返すことに注意してください。`force`で具体的な List に変換します。

[MetaScala] と違って、`sing`は`implicit`を使っていません。
一般に、`implicit`は __modular__ ではありません。小さな method から大きな method を組み立てるのが困難です。




## 計算モデル

Scala の型レベルプログラミングは:

* Pure(副作用なし)なオブジェクト指向です。(そんな言語今までありますか？)
* 実引数は、typemethod に渡すまえに評価されます。
* 型レベルの`eq`を現実的なパフォーマンスで提供できません。
* Typemethod 呼び出しはメモ化されます。
* 貪欲です。Concrete invocation は前もって計算されます。

フィボナッチ数の例:

```scala
    type fibonacci[n <: sing.Nat] = sing.`if`[n#lt[_2], sing.const0[n], FibElse[n]]#apply#asNat

    trait FibElse[n <: sing.Nat] extends sing.Function0 {
        type self = FibElse[n]
        override type apply = fibonacci[n#decrement]#plus[fibonacci[n#decrement#decrement]]
    }
```

この`fibonacci`は`O(n)`で動きます。しかし:

```scala
    type fibonacci[n <: sing.Nat] = sing.`if`[n#lt[_2], sing.const0[n], FibElse[n]]#apply#asNat

    trait FibElse[n <: sing.Nat] extends sing.Function0 {
        type self = FibElse[n]
        override type apply = fibonacci[n#minus[_1]]#plus[fibonacci[n#decrement#decrement]]
    }
```

これは`O(n^2)`になります。再帰呼び出し中の式のカタチが異なっており、メモ化されないからです。
C++プログラマの方は [C++ Template Metaprogramming] の APPENDIX C.3.1 をご覧ください。




## `sing`の問題点


### ユーザ定義型

型レベルの`asInstanceOf`を`sing.Any.asXXX`で実装しましたが、これによって`sing`の利用者が
kind を作ることが不可能になりました。代わりに`sing.TupleN`や`sing.map`を駆使する必要があります。


### Assertion

型レベルの assertion は実装できないと思われます。(実際には、コンパイラに意図的な
stack-overflow を引き起こす方法がありますが、有用な情報をユーザに表示できません。)
ただし、concrete invocation では`sing.Test.assertTrue`が使用できます。実装は上記の`myAssert`と同じです。


### 型安全性

`sing.Any.asXXX`の不正な呼び出しはコンパイルエラーにならず、`Nothing`的なものを返します。
`Nothing`は型レベルの`null`であり、`null`は災害です。


### Boxing

フツーの型を便利な機能(`eq`や`isInstanceOf`など)そのままに`sing`の世界へ変換することができません。
理論的には可能ですが、パフォーマンスが現実的になりません。



## 落とし穴


### 型が複雑になると遅くなる

C++プログラマの方は [C++ Template Metaprogramming] の APPENDIX C.3.7 を見てください。
感覚的には`O(n^2)`です。これは深刻な欠陥かもしれません。(nsc/symtab/Types.scala の`isGround`が膨大な回数呼ばれる。)


### class 内 class を避ける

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

このようなカタチをしたクラスは、コンパイルがとても遅くなる場合があります。(nsc/symtab/Names.scala の`equals`が遅いと思われる。)
面倒になりますが、object 内 class なら問題ないです。


### `case class`は遅くない

`case`を付けてもコンパイル時間に影響しないようです。おかげで singmethod を簡単に定義できます。


### Kind に実装を書かない

```scala
    trait MyKind extends sing.Any {
        type foo <: sing.Nat
        type bar = foo#plus[foo] // !!?
    }
```

Kind に実装を書くと(ここでは`bar`が)間違った型を返すことがあります。回避策は、実装専用の中間クラスを作ることです。(Javaと同じように)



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
[Scalaで型レベルプログラミング]: http://d.hatena.ne.jp/kmizushima/20090418/1240072077 "Scalaで型レベルプログラミング"
[C++ Template Metaprogramming]:http://www.amazon.com/Template-Metaprogramming-Concepts-Techniques-Beyond/dp/0321227255 "C++ Template Metaprogramming"
