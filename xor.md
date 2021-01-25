Check if odd no. of values are true. [:newspaper:] [:blue_book:]
> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```elm
xor[n] a b ...
-- a: a boolean value
-- b: another boolean value
```

```elm
import Boolean exposing (..)

xor True False
-- True

xor True True
-- False

xor4 True True True False
-- True

xor4 True True True True
-- False
```

<br>
<br>


## References

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XOR gate](https://en.wikipedia.org/wiki/XOR_gate)
- [Exclusive or](https://en.wikipedia.org/wiki/Exclusive_or)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#xor
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/xor

[and]: https://github.com/elmw/extra-boolean/wiki/and
[or]: https://github.com/elmw/extra-boolean/wiki/or
[not]: https://github.com/elmw/extra-boolean/wiki/not
[xor]: https://github.com/elmw/extra-boolean/wiki/xor
[xnor]: https://github.com/elmw/extra-boolean/wiki/xnor
