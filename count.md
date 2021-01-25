Count no. of true values. [:newspaper:] [:blue_book:]
> Can be used to implement one-hot / one-cold detector.<br>

<br>

```elm
count[n] a b ...
-- a: a boolean value
-- b: another boolean value
```

```elm
import Boolean exposing (..)

count True True
-- 2   ^    ^

count True False
-- 1   ^

count4 True True True False
-- 3    ^    ^    ^

count4 False True False False
-- 1          ^
```

<br>
<br>


## References

- [Parallel method: Bit Twiddling Hacks](http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel)
- [bit-twiddle: @mikolalysenko](https://www.npmjs.com/package/bit-twiddle)
- [count-bits: @DenQ](https://www.npmjs.com/package/count-bits)
- [popcnt32: @emilbayes](https://www.npmjs.com/package/popcnt32)

[:newspaper:]: https://package.elm-lang.org/packages/elmw/extra-boolean/latest/Boolean#count
[:blue_book:]: https://github.com/elmw/extra-boolean/wiki/count
