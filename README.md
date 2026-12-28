<img src="assets/icon.svg" width="64" height="64" alt="">

# scip-blood

A [SCIP](https://scip-code.org) indexer for [Blood](https://blood-lang.org), written in Blood. It
gives code hosts and tools precise go-to-definition, find-references and hover text for Blood
projects.

## Use

You need Blood 0.0.25 on your `PATH`, and clang to build.

```bash
blood build -o scip-blood
./scip-blood path/to/project        # writes index.scip in the current directory
```

`path/to/project` holds a `package.blood` or a `workspace.blood`, and has to load: run `blood check`
there first. When the compiler cannot load it, `scip-blood` prints the reason and writes nothing.

| Option | |
| --- | --- |
| `-o`, `--output FILE` | where to write the index (default `index.scip`) |
| `--blood PATH` | the `blood` binary to ask (default: the one on `PATH`) |
| `-j`, `--jobs N` | how many `blood lsp` processes run at once (default 4) |
| `--unresolved` | list every name that could not be resolved |
| `-q`, `--quiet` | print only errors |

The same command on the same sources writes the same bytes. `-j` changes nothing but the recorded
command line.

## What is indexed

- Every declaration: structs, enums, traits, services, layers, `impl`s, functions, constants,
  refined types and tests, with their fields, variants, parameters and type parameters.
- Locals, including pattern bindings, closure parameters and names inside `"$strings"`.
- References to all of these, and to the standard library and dependencies.
- Signatures, documentation, kinds and enclosing ranges, plus which types implement which traits and
  services.

A symbol looks like `scip-blood blood shop 0.1.0 shop/cart/Line#total().`

## How it works

`blood lsp` is asked about every identifier, and `blood map` and `blood show` describe the standard
library. The compiler gives no answer for some names, such as field accesses, bare `.Variant`s,
named arguments and type parameters. `scip-blood` works those out from scopes and types.

| File | |
| --- | --- |
| `src/project.blood` | finds the packages and their sources |
| `src/lex.blood`, `src/outline.blood`, `src/types.blood` | read tokens, declarations and types |
| `src/lsp.blood`, `src/toolchain.blood` | ask the compiler |
| `src/names.blood`, `src/symbol.blood` | hold every declaration and its SCIP symbol |
| `src/bind.blood` | decides what each name in a file means |
| `src/index.blood`, `src/indexer.blood` | build the index, and run the whole |

## Limits

- Members that `@derive` generates have no source to point at, so uses of them stay unresolved.
- Labels in attributes, such as `name` in `@sql.Table(name: "users")`, are not indexed.
- A bare `.Variant` whose type is only settled by later code stays unresolved.
- Names the compiler looks up from text, such as a deriver's `"impl sql.Row for {T}"`, are not
  indexed.

The first and third are counted in the summary line, and `--unresolved` lists them.

## Develop

```bash
blood check && blood lint && blood test
UPDATE_SNAPSHOT=1 blood test src/indexer_tests.blood   # then review testdata/shop.snapshot
bproto generate --out src/bindings --proto-path proto scip.proto   # after changing proto/scip.proto
```

`testdata/shop.snapshot` shows every occurrence and symbol in a small project, under the source it
belongs to.
