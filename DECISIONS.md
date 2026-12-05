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

## D3. `[]` is for generics, `{}` for list-like contents, and `#` marks an exception to a rule

2026-12-05.

**Chosen.**
- **`[]` holds only a generic's types,** as `List[Int]` and `Array[Text, #len: 3]`.
- **`{}` holds the contents of anything list-like,** not only a `List`, as `{10, 20, 30}` and
  `{"Tankun", "Mult", "Claude"}`.
- **`#` marks an exception to a rule,** where something stands that the rule there wouldn't allow:
  - `#len: 3` is a setting, not a type, inside a generic's `[]`;
  - `#{newln}` inside text fills in a value, so these braces aren't a list. Text fills its braces this way by default
    (Tankun's sketch), and `newln` is a built-in name for a line break.

```
unused bxs Array[Text, #len: 3] = {"Tankun", "Mult", "Claude"};
unused xs List[Int] = {10, 20, 30};
std::print("Hello, World!#{newln}");
```

**Why this won.** Each bracket has one job, and the few places one does something else are marked where they stand.

**Tankun's words.** His first sketch (D1) says `[]` is for generics only, `{}` for list-like things, and `#` for a
rule exception; then "No, `{}` means list-like stuff, just like I said", then, asked "Is that right?", the owner
chose: "yea"

## D4. Every statement ends with `;`, and a block's opening line and its `end` don't

2026-12-05.

**Chosen.** A statement ends with `;`, so it can run over as many lines as it needs with no brackets or marks to carry
it on. A block's opening line, as `proc double(a Int) Int`, and its `end` aren't statements, so they take none.

```
proc double(a Int) Int
    return a * 2;
end
```

**Weighed.**
- Line ends, as Go inserts its semicolons there and Wax ends a statement at its line's end. A long statement then needs
  brackets to carry it onto the next line (Wax D8).

**Why this won.** Where a statement ends is written, not worked out from the line, and long ones wrap freely.

**Tankun's words.** On ending statements with `;`, asked "Go with that?", the owner chose: "Y"

## D5. `()` belongs to procedures, and grouping maths is the exception `#( )`

2026-12-05.

**Chosen.** `()` is a procedure's, methods included: its parameters where it's declared, and its arguments where it's
called. Grouping maths is another job, so, as D3 marks a bracket doing another job, it's written `#( )`:

```
proc double(a Int) Int
    return a * 2;
end

total _ = #(a + b) * 2;
```

**Weighed.**
- Grouping maths with plain `( )` as an unmarked exception, as nearly every language does. `()` would then have two
  jobs with nothing to tell them apart but what's before it.
- Something else for grouping, with no `#`. A new bracket for a job D3's rule already covers.

**Why this won.** `()` always means a procedure, and the one other job it does is marked where it's done, as D3 has
it.

**Tankun's words.** On grouping maths, asked "Go with `#(a + b)` for grouping?", the owner chose: "Y"

## Open

From Tankun's first sketch, not decided yet:
- **A name, then its type,** as `a Int`.
- **Labels exist.**
- **`::` reaches into a module,** as `std::print`, since `.` would look like a method.
- **`.` is an umbrella for going more specific,** as `proc.main`, settled by what disambiguates it.
- **`unused`, from Wax.**
- **The required formatting.**
