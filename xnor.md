Check if even no. of values are true. [:newspaper:] [:blue_book:]
> Similar: [xor], [xnor].<br>
> Similar: [and], [or], [not], [xor].

<br>

```elm
xnor[n] a b ...
-- a: a boolean value
-- b: another boolean value
```

```elm
import Boolean exposing (..)

xnor True True
-- True

xnor False True
-- False

xnor4 True True False False
-- True

xnor4 True True True False
-- False
```

<br>
<br>


## References

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Xor operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/xor-operator)
- [XNOR gate](https://en.wikipedia.org/wiki/XNOR_gate)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#xnor
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/xnor

[and]: https://github.com/elmw/extra-boolean/wiki/and
[or]: https://github.com/elmw/extra-boolean/wiki/or
[not]: https://github.com/elmw/extra-boolean/wiki/not
[xor]: https://github.com/elmw/extra-boolean/wiki/xor
[xnor]: https://github.com/elmw/extra-boolean/wiki/xnor
