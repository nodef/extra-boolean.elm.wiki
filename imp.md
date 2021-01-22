Check if antecedent ⇒ consequent (x ⇒ y). [:newspaper:] [:blue_book:]

<br>

```elm
imp a b
-- a: antecedent
-- b: consequent
```

```elm
import Boolean exposing (..)

imp False False
-- True

imp False True
-- True

imp True True
-- True

imp True False
-- False
```

<br>
<br>


## References

- [Boolean opeartors: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [IMPLY gate](https://en.wikipedia.org/wiki/IMPLY_gate)
- [Material conditional](https://en.wikipedia.org/wiki/Material_conditional)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#imp
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/imp
