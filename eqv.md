Checks if antecedent <=> consequent (x <=> y). [:newspaper:] [:blue_book:]

```elm
eqv(x, y);
-- x: antecedent
-- y: consequent
```

```elm
import Boolean exposing (..)

eqv(false, false);
-- true

eqv(true, true);
-- true

eqv(false, true);
-- false

eqv(true, false);
-- false
```

### references

- [Boolean opeartors: QBasic 1.1](https:--www.qbasic.net/en/reference/qb11/Operators/htm)
- [Eqv operator: Microsoft Docs](https:--docs.microsoft.com/en-us/office/vba/language/reference/user-interface-help/eqv-operator)

[<=>]: https:--en.wikipedia.org/wiki/Logical_biconditional
[:running:]: https:--npm.runkit.com/@extra-boolean/eqv
[:vhs:]: https:--asciinema.org/a/337222
[:package:]: https:--www.npmjs.com/package/@extra-boolean/eqv
[:moon:]: https:--www.npmjs.com/package/@extra-boolean/eqv.min
[:ledger:]: https:--unpkg.com/@extra-boolean/eqv/
