# Flint's decisions

Each decision as Tankun made it, newest last, with his words. Flint is a fork of Go: what isn't decided here is Go's.

## D1. Flint is a Go fork with Wax's memory model

2026-12-05.

**Chosen.** Flint, short for "free lint", is a fork of Go, with Wax's memory model: every name owns its own value, so
changing one never changes another (Wax D15, Unio D130).

**Tankun's words.** His first message, naming Flint and sketching it, has code.

## D2. Every procedure writes its result type, `void` when it gives nothing

2026-12-05.

**Chosen.** A procedure's result type comes after its `()`, as `proc double(a Int) Int`. One that gives nothing writes
`void`, every one of them, not only where `void` is needed to tell a line apart from something else, as in
`proc.main() void`, which without it could read as calling a method `main` on `proc`.

```
proc double(a Int) Int
    return a * 2;
end

proc.main() void
    std::print("Hello, World!#{newln}");
    return void;
end
```

**Weighed.**
- Nothing written meaning nothing given back, with `void` only where a line needs telling apart, as Tankun's sketch
  first had it. Some procedures would write `void` and others wouldn't, for the same thing.

**Why this won.** One way to say a procedure gives nothing, wherever it is.

**Tankun's words.** "`void` is a disambu, i can't spell", then, asked "So the setup question stands: start Flint's own
decision log in a private `Soclets/Flint` repository?", the owner chose: "Make repo. I think every should follow, if
one used disambiguator"

## Open

From Tankun's first sketch, not decided yet:
- **Statements end with `;`,** and blocks close with `end`.
- **`()` belongs to procedures only,** methods included.
- **A name, then its type,** as `a Int`.
- **`[]` is for generics only** (`List[Int]`), and **`{}` holds a list's contents,** for any list-like type.
- **Labels exist.**
- **Text fills its braces by default.**
- **`::` reaches into a module,** as `std::print`, since `.` would look like a method.
- **`.` is an umbrella for going more specific,** as `proc.main`, settled by what disambiguates it.
- **`#` marks an exception to a rule,** as `#len: 3` inside generics brackets and `#{newln}` inside text.
- **`unused`, from Wax.**
- **The required formatting.**
