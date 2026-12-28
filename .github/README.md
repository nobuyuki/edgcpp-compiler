# EDG C/C++ front end 7.0 with additional fixes

This is an unofficial fork of the [EDG Compiler Project](https://github.com/edgcpp/compiler).
It keeps the 7.0 release as its base and adds bug fixes and better GCC
compatibility. It is not affiliated with or supported by the EDG project.

For the front end itself, see the [original README](../README.md), the
[build instructions](../BUILD.md) and the
[documentation](https://edgcpp.org/doc/).

## Branches

| Branch | Contents |
|---|---|
| `main` | Copy of the upstream `main`, without changes |
| `edg-bugs-7.0` | 7.0 and fixes for bugs in the front end |
| `gnu-compat-7.0` | `edg-bugs-7.0` and changes that follow GCC more closely |

Use `gnu-compat-7.0` to get everything, or `edg-bugs-7.0` for the bug fixes
alone:

```
git clone --filter=blob:none -b gnu-compat-7.0 https://github.com/nobuyuki/edgcpp-compiler.git
```

## What is changed

`edg-bugs-7.0` mostly fixes code that was rejected, crashed the front end or
was given the wrong meaning:

- generic lambdas, parameter packs and names found in templates
- constraints, concepts and requires-expressions
- coroutines
- constant evaluation
- lifetimes of temporaries and destruction of variables

`gnu-compat-7.0` adds, among others:

- the vector shuffle and conversion builtins in constant expressions
- operations that mix vectors and scalars
- the `target` attribute on member operators and virtual functions
- `__PRETTY_FUNCTION__` in the form GCC gives it
- `_FloatN` builtins and `__int128` conversions

Each commit fixes one problem, and most commit messages contain a small
example. To list them:

```
git log 7.0..edg-bugs-7.0
git log edg-bugs-7.0..gnu-compat-7.0
```

## Tests

EDG's own test suite (45,447 tests) was run on both branches in the
configurations `edg_x86_64` and `edg_x86_64_cp`. It records one regression,
`coro-return-type-and-wrapper`, where the new behavior is that of Clang.
The 32-bit configurations were not run.

Known difference from GCC: in a template that is never instantiated,
`__builtin_memset(int() - char(), 0, 0)` is an error at once (`pr83814`).

## How the branches are maintained

- The base stays at 7.0. Fixes from upstream are taken one by one with
  `git cherry-pick -x`; upstream `main` is not merged.
- `gnu-compat-7.0` follows `edg-bugs-7.0` by merging it.
- A later EDG release gets new branches of its own.

## License

The same as upstream: see [LICENSE.txt](../LICENSE.txt).
