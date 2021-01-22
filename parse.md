Converts string to boolean. [:newspaper:] [:blue_book:]

<br>

```elm
parse s
-- s: a string
```

```elm
import Boolean exposing (..)

parse "not true"
-- False

parse "inactive"
-- False

parse "not off"
-- True

parse "truthy"
-- True
```

<br>
<br>


## References

- [boolean: @thenativeweb](https://www.npmjs.com/package/boolean)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#parse
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/parse
