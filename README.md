# Incremental Adler-32 checksums

Whole-slice and incremental Adler-32 with initial or resumed checksum state.

## Modules

- [adler2](src/adler2.spec.mkt) · [implementation](src/adler2.mkt)

## Use with Kamotsu

This [Makoto](https://github.com/soramitsu/makoto) source library uses the package name `adler2`. With a matching Kamotsu toolchain on your path, run these commands from a directory for sibling checkouts.

```sh
git clone https://github.com/soramitsu/makoto-adler2.git adler2
kamotsu --package adler2 check
kamotsu --package adler2 test
```

A sibling application can import the package from its `Kamotsu.toml`.

```toml
[dependencies]
adler2 = { path = "../adler2" }
```

## License

[Apache License 2.0](LICENSE).
