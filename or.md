Check if any value is true. [:newspaper:] [:blue_book:]

<br>

```elm
or[n] a b ...
-- a: a boolean value
-- b: another boolean value
```

```elm
import Boolean exposing (..)

or True True
-- True

or True False
-- True

or False True
-- True

or False False
-- False
```

<br>
<br>


## References

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [OR gate](https://en.wikipedia.org/wiki/OR_gate)
- [Logical disjunction](https://en.wikipedia.org/wiki/Logical_disjunction)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#or
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/or
