Checks if antecedent ⇔ consequent (x ⇔ y). [:newspaper:] [:blue_book:]

> Similar: [eq], [neq].<br>
> Similar: [imply], [eq].

<br>

```elm
eqv a b
-- a: antecedent
-- b: consequent
```

```elm
import Boolean exposing (..)

eqv False False
-- True

eqv True True
-- True

eqv False True
-- False

eqv True False
-- False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Eqv operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)
- [Logical biconditional]: https://en.wikipedia.org/wiki/Logical_biconditional
- [Logical equality](https://en.wikipedia.org/wiki/Logical_equality)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#eqv
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/eqv

[imply]: https://github.com/elmw/extra-boolean/wiki/imply
[eq]: https://github.com/elmw/extra-boolean/wiki/eq
[neq]: https://github.com/elmw/extra-boolean/wiki/neq
