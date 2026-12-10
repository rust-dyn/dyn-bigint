# dyn-bigint

[![crates.io](https://img.shields.io/badge/crates.io-v0.5.1-orange)](https://crates.io/crates/dyn-bigint)
[![docs](https://img.shields.io/badge/docs-passing-brightgreen)](https://docs.rs/dyn-bigint)
[![rustc 1.60+](https://img.shields.io/badge/rustc-1.60+-red.svg)](https://rust-lang.github.io/rfcs/2495-min-rust-version.html)
[![master](https://img.shields.io/badge/master-passing-34D058?logo=github&logoColor=959DA5&labelColor=444D56)](https://github.com/rust-dyn/dyn-bigint/actions)

A lightweight arbitrary-precision integer library for Rust.

`dyn-bigint` provides [`BigInt`] and [`BigUint`]: signed and unsigned integers that grow to fit their value. The usual arithmetic, bitwise, and conversion operations are overloaded, so large integers can be used the same way as primitive integers. The implementation is pure Rust and works in `no_std` environments that provide `alloc`.

[`BigInt`]: https://docs.rs/dyn-bigint/latest/dyn_bigint/struct.BigInt.html
[`BigUint`]: https://docs.rs/dyn-bigint/latest/dyn_bigint/struct.BigUint.html

## Installation

Add this to your `Cargo.toml`:

```toml
[dependencies]
dyn-bigint = "0.5.1"
```

## Example

```rust
use dyn_bigint::BigUint;
use num_traits::One;

fn fib(n: usize) -> BigUint {
    let mut f0 = BigUint::ZERO;
    let mut f1 = BigUint::ONE;
    for _ in 0..n {
        let f2 = &f0 + &f1;
        f0 = f1;
        f1 = f2;
    }
    f0
}

fn main() {
    // This is a very large number.
    println!("fib(1000) = {}", fib(1000));
}
```

Values parse from strings and convert to and from the primitive integer types:

```rust
use dyn_bigint::BigInt;

let a: BigInt = "123456789012345678901234567890".parse().unwrap();
let b = BigInt::from(2);
assert_eq!(&a * &b, "246913578024691357802469135780".parse().unwrap());
```

## Types

| Type | Description |
| --- | --- |
| `BigUint` | Unsigned integer, stored as a vector of digits. |
| `BigInt` | Signed integer: a `BigUint` magnitude together with a `Sign`. |
| `Sign` | `Minus`, `NoSign`, or `Plus`. |
| `ToBigInt`, `ToBigUint` | Fallible conversions into `BigInt` and `BigUint`. |

Both types support addition, subtraction, multiplication, division, remainder, exponentiation (`pow`), modular exponentiation (`modpow`), integer roots, shifts, and bitwise operations. Magnitudes convert to and from decimal strings, radices 2 through 36, and big- or little-endian bytes.

## Features

The `std` feature is enabled by default. It provides `std::error::Error` implementations and some internal floating-point approximations. Disable it with `default-features = false` when building for `no_std`. Heap storage of digits always comes from `alloc`.

| Feature | Enables |
| --- | --- |
| `std` (default) | `std::error::Error` and the internal approximations noted above. |
| `serde` | Portable [`Serialize`] and [`Deserialize`] for `BigInt` and `BigUint`. The format does not depend on the platform digit size. |
| `rand_0_10` | Random `BigInt` and `BigUint` values with `rand` 0.10. |
| `rand_0_9` | The same random API for `rand` 0.9. |
| `rand_core_0_10`, `rand_core_0_9` | Only the `BigRng` extension traits, without `rand` distributions. |
| `arbitrary` | [`arbitrary::Arbitrary`] for fuzzing. |
| `quickcheck` | [`quickcheck::Arbitrary`] for property tests. |

[`Serialize`]: https://docs.rs/serde/latest/serde/trait.Serialize.html
[`Deserialize`]: https://docs.rs/serde/latest/serde/trait.Deserialize.html
[`arbitrary::Arbitrary`]: https://docs.rs/arbitrary/latest/arbitrary/trait.Arbitrary.html
[`quickcheck::Arbitrary`]: https://docs.rs/quickcheck/latest/quickcheck/trait.Arbitrary.html

### Random numbers

Enable the feature that matches the `rand` version you depend on. Both `rand` features may be enabled together; each one gets its own `BigRng` trait.

```toml
[dependencies]
rand = "0.10"
dyn-bigint = { version = "0.5.1", features = ["rand_0_10"] }
```

```rust
use dyn_bigint::{BigInt, BigRng010};
use rand::rngs::SmallRng;
use rand::SeedableRng;

let mut rng = SmallRng::seed_from_u64(42);
let a = rng.random_bigint(1000);

let low = BigInt::from(-10_000);
let high = BigInt::from(10_000);
let b = rng.random_bigint_range(&low, &high);

println!("{}", a * b);
```

`BigRng09` is the corresponding trait for `rand` 0.9. With either full `rand` feature, `RandomBits`, `UniformBigInt`, and `UniformBigUint` implement the `rand` distribution traits.

### Serialization

```toml
[dependencies]
dyn-bigint = { version = "0.5.1", features = ["serde"] }
serde = { version = "1", features = ["derive"] }
```

## Compatibility

`dyn-bigint` is tested on rustc 1.60 and newer. That is the minimum supported Rust version.

## Alternatives

Other crates make different trade-offs around width, allocation, and native libraries.

| Crate | License | Min rustc | Implementation | Features |
| --- | --- | --- | --- | --- |
| **`dyn-bigint`** | MIT OR Apache-2.0 | 1.60 | pure Rust | dynamic width, number-theoretic functions |
| [`awint`] | MIT OR Apache-2.0 | 1.70 | pure Rust | fixed width, heap or stack, concatenation macros |
| [`bnum`] | MIT OR Apache-2.0 | 1.87 | pure Rust | fixed width, parity with Rust primitives including floats |
| [`crypto-bigint`] | MIT OR Apache-2.0 | 1.85 | pure Rust | fixed width, stack only |
| [`ibig`] | MIT OR Apache-2.0 | 1.49 | pure Rust | dynamic width, number-theoretic functions |
| [`rug`] | LGPL-3.0+ | 1.85 | bundles [GMP] via [`gmp-mpfr-sys`] | GMP, MPFR, and MPC |

[`awint`]: https://crates.io/crates/awint
[`bnum`]: https://crates.io/crates/bnum
[`crypto-bigint`]: https://crates.io/crates/crypto-bigint
[`ibig`]: https://crates.io/crates/ibig
[`rug`]: https://crates.io/crates/rug
[GMP]: https://gmplib.org/
[`gmp-mpfr-sys`]: https://crates.io/crates/gmp-mpfr-sys

## License

Licensed under either of

* [Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0)
* [MIT license](http://opensource.org/licenses/MIT)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.


