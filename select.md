Checks if ith value is true. [:newspaper:] [:blue_book:]

<br>

```elm
select[n] i a b ...
-- i: index
-- a: 1st boolean
-- b: 2nd boolean
```

```elm
import Boolean exposing (..)

select 0 True False
-- True   ^

select 1 True False
-- False        ^

select4 1 True True False False
-- True         ^

select4 2 True True False False
-- False              ^
```

<br>
<br>


## References

- [mux: @thi.ng/dlogic](https://docs.thi.ng/umbrella/dlogic/modules.html#mux)
- [Multiplexer](https://en.wikipedia.org/wiki/Multiplexer)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#select
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/select
