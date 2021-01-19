Converts string to  [:newspaper:] [:blue_book:]

```elm
parse(s);
-- s: a string
```

```elm
import Boolean exposing (..)

parse('not true');
-- false

parse('inactive');
-- false

parse('not off');
-- true

parse('truthy');
-- true
```

### references

- [boolean: @thenativeweb](https:--www.npmjs.com/package/boolean)

[:running:]: https:--npm.runkit.com/@extra-boolean/parse
[:vhs:]: https:--asciinema.org/a/337225
[:package:]: https:--www.npmjs.com/package/@extra-boolean/parse
[:moon:]: https:--www.npmjs.com/package/@extra-boolean/parse.min
[:ledger:]: https:--unpkg.com/@extra-boolean/parse/
