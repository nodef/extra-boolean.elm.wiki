Check if any value is false. [:newspaper:] [:blue_book:]
> Similar: [and], [nand].<br>
> Similar: [and], [or], [not], [xor].

<br>

```elm
nand[n] a b ...
-- a: a boolean value
-- b: another boolean value
```

```elm
import Boolean exposing (..)

nand True False
-- True

nand True True
-- False

nand4 True True False True
-- True

nand4 True True True True
-- False
```

<br>
<br>


## References

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [And operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/and-operator)
- [NAND gate](https://en.wikipedia.org/wiki/NAND_gate)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#nand
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/nand

[and]: https://github.com/elmw/extra-boolean/wiki/and
[or]: https://github.com/elmw/extra-boolean/wiki/or
[not]: https://github.com/elmw/extra-boolean/wiki/not
[xor]: https://github.com/elmw/extra-boolean/wiki/xor
[nand]: https://github.com/elmw/extra-boolean/wiki/nand
