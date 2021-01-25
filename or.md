Check if any value is true. [:newspaper:] [:blue_book:]
> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```elm
or[n] a b ...
-- a: a boolean value
-- b: another boolean value
```

```elm
import Boolean exposing (..)

or True False
-- True

or False False
-- False

or4 False True False True
-- True

or4 False False False False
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

[and]: https://github.com/elmw/extra-boolean/wiki/and
[or]: https://github.com/elmw/extra-boolean/wiki/or
[not]: https://github.com/elmw/extra-boolean/wiki/not
[xor]: https://github.com/elmw/extra-boolean/wiki/xor
[nor]: https://github.com/elmw/extra-boolean/wiki/nor
