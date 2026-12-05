# Flint

Flint ("free lint") is a programming language by Tankun Sriket: a fork of Go, with Wax's memory model, where every
name owns its own value. It's being designed; nothing is built yet. The design is in `DECISIONS.md`.

## Licences

Flint is licensed as Wax is:

- [`LICENSE`](LICENSE): Apache-2.0 WITH LLVM-exception, for the implementation, once there is one, and the tools in
  this repository. It allows commercial use and gives a patent promise. Code taken from Go keeps Go's own BSD licence
  and notice beside it.
- [`LICENSE-MIT-0`](LICENSE-MIT-0): MIT-0, for examples and demos, and every code sample inside the Markdown files.
  Copy and remix them freely, with no credit needed.
- [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0): CC BY 4.0, for the text of this repo's Markdown files, including this
  README and `DECISIONS.md`, apart from their code samples. Credit them as `Flint GitHub repo text:
  https://github.com/Soclets/Flint`, say they're under CC BY 4.0, and say whether you changed them.

[`REUSE.toml`](REUSE.toml) maps each file to its licence.
