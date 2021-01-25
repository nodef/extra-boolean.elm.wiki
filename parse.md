Converts string to boolean. [:newspaper:] [:blue_book:]

<br>

```elm
parse s
-- s: a string
```

```elm
import Boolean exposing (..)

parse "1"
parse "truthy"
parse "not off"
-- True

parse "not true"
parse "inactive"
parse "disabled"
-- False
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)
- [normalize-bool: @watson](https://www.npmjs.com/package/normalize-bool)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#parse
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/parse
