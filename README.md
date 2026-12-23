# rattle-rope

Tree-structured UTF-8 `Rope` ($O(\log N)$ split/concat/insert/delete) & append-only undo/redo `PieceTable` — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_rope`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_rope_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
