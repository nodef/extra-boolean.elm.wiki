Checks if antecedent ⇏ consequent (a ⇏ b). [:newspaper:] [:blue_book:]

> Similar: [imply], [nimply].<br>
> Similar: [imply], [eq].

<br>

```elm
nimply a b
-- a: antecedent
-- b: consequent
```

```elm
import Boolean exposing (..)

nimply True False
-- True

nimply True True
-- False

nimply False True
-- False

nimply False False
-- False
```

<br>
<br>


## References

- [Boolean operators: QBasic 1.1](https://www.qbasic.net/en/reference/qb11/Operators/Boolean.htm)
- [Imp operator: Microsoft Docs](https://docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/imp-operator)
- [NIMPLY gate](https://en.wikipedia.org/wiki/NIMPLY_gate)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#nimply
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/nimply

[imply]: https://github.com/elmw/extra-boolean/wiki/imply
[eq]: https://github.com/elmw/extra-boolean/wiki/eq
[nimply]: https://github.com/elmw/extra-boolean/wiki/nimply
