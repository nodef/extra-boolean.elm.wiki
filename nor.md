Check if all values are false. [:newspaper:] [:blue_book:]
> Similar: [or], [nor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```elm
nor[n] a b ...
-- a: a boolean value
-- b: another boolean value
```

```elm
import Boolean exposing (..)

nor False False
-- True

nor True False
-- False

nor4 False False False False
-- True

nor4 False False True False
-- False
```

<br>
<br>


## References

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Or operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/or-operator)
- [NOR gate](https://en.wikipedia.org/wiki/NOR_gate)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#nor
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/nor

[and]: https://github.com/elmw/extra-boolean/wiki/and
[or]: https://github.com/elmw/extra-boolean/wiki/or
[not]: https://github.com/elmw/extra-boolean/wiki/not
[xor]: https://github.com/elmw/extra-boolean/wiki/xor
[nor]: https://github.com/elmw/extra-boolean/wiki/nor
