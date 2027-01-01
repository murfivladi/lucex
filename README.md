<div align="center">

# luceX

**An experimental programming language, forked from [Blood](https://github.com/anomalyco/blood).**

[Build](#build-it) · [Guide](docs/guide/README.md) · [Examples](examples/README.md)

</div>

> [!WARNING]
> luceX is an independent, non-commercial experiment. It is not affiliated with or endorsed by Anomaly, the makers of Blood.
> Blood itself is early pre-alpha, and luceX inherits its [known gaps](.github/SECURITY.md#what-blood-does-and-doesnt-protect). Don't use it in production.

## What differs from Blood

- The command is `luceX` instead of `blood`, including in its help and error messages.
- Programs run on any 64-bit Intel or AMD CPU by default. Blood needs AVX2 (Intel Haswell, AMD Zen or newer). To get AVX2 speed back on a newer CPU, set `BLOOD_CPU=x86-64-v3`, or `native` for the machine you build on.

Everything else still has Blood's names: source files end in `.blood`, projects have a `package.blood`, environment variables start with `BLOOD_`, and the cache is in `~/.cache/blood`. The guides in `docs/` are Blood's, so where they say `blood`, type `luceX`.

## Build it

luceX has no releases of its own yet. The compiler is written in its own language, so a pinned Blood release builds it. You need Linux or macOS, Clang 16+, `jq`, and about 8 GB of RAM.

```sh
git clone https://github.com/murfivladi/blood.git lucex && cd lucex
.github/release/seed.sh linux-x86_64   # or linux-arm64, macos-arm64
export PATH="/tmp/seed:$PATH"          # use the path that seed.sh prints

sh tools/stage-bootstrap-ws.sh /tmp/lucex-ws
(cd /tmp/lucex-ws && BLOOD_JOBS=1 BLOOD_CPU=x86-64 blood build --dev --db /tmp/lucex-db blood.drive.main -o /tmp/luceX)
```

`BLOOD_JOBS=1` keeps memory use down. With plenty of RAM, leave it out for a faster build. Leave out `--dev` for an optimized compiler.

The Linux x86-64 seed itself needs AVX2, so do this step on a newer computer. `BLOOD_CPU=x86-64` makes the finished `luceX` run on old CPUs too.

Then build the standard library for it and try it out:

```sh
BLOOD_JOBS=1 /tmp/luceX build --std-store /tmp/lucex-std   # from the repository root
export BLOOD_STD_STORE=/tmp/lucex-std

/tmp/luceX new hello && cd hello
/tmp/luceX test
/tmp/luceX run
```

Don't use `luceX update` or `luceX toolchain`: they still install official Blood releases, not luceX.

## Get updates from Blood

```sh
git remote add upstream https://github.com/anomalyco/blood.git
git fetch upstream
git merge upstream/dev
```

## License

[MIT](LICENSE), the same as Blood. Copyright (c) 2026 Anomaly. Parts of the code come from other projects; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) and [UNICODE-LICENSE.txt](UNICODE-LICENSE.txt).
