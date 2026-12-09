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

(Changed by D33: `void` is gone; a procedure with no result type gives nothing.)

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

(Changed by D32: a generic's types go in `<>`, and `[]` holds labelled settings and positions, so `#len:` is plain `[len: …]`.)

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

(Replaced by D35: no `;`; a statement ends at its line, as in Go.)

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

## D6. Flint allows one way: wherever two would say the same thing, the other is refused

2026-12-05.

**Chosen.** Flint is its own linter, as its name, "free lint", says: wherever two ways of writing would mean the same
thing, it allows exactly one, and refuses the other with the allowed one as the fix. Each later decision says which
way is the one.

**Why this won.** Every Flint program reads in one style, with no linter to install or configure.

**Tankun's words.** "There's no type inference in Flint. Since it forces **one** style (like its name says Free lint,
Flint).
As for `_` shortening, it forces it when possible.

```
xs = _ + 6
```

yk?", then, asked "Log those three?", the owner chose: "Y"

## D7. A name is made with its type written: there's no type inference

2026-12-05.

**Chosen.** A name, then its type, everywhere a name is made: a parameter, as `a Int`, and a new name, as
`count Int = 3;`. The type is always written; it's never worked out from the value, and nothing stands in for it.
`name = value;` only changes a name.

```
xs List[Int] = {10, 20, 30};
count Int = 3;
count = 4;
```

**Weighed.**
- `count _ = 3;`, the type assumed from the value, as Wax writes `count: _ = 3` (Wax D209). A second way to make a
  name, against D6.

**Why this won.** Making a name always looks the same, and its type is always on the page.

**Tankun's words.** As in D6.

## D8. `_` is forced wherever a change reads what it changes

2026-12-05.

**Chosen.** `_` is the current value of what's being changed, as in Wax (Wax D147). Where a change reads the name it
changes, `_` must be used: `xs = xs + 6;` is refused, with `xs = _ + 6;` as the fix, by D6.

**Why this won.** One way to write a change that reads its own value.

**Tankun's words.** As in D6.

(Changed by D22: `_` is the one assumed from where it stands, of which this is one place.)

## D9. Labels are declared on a `labels {…};` line, as Wax's are

2026-12-05.

**Chosen.** A procedure declares its labels as Wax does (Wax D41, D42), on a `labels` line right under its first line,
each pair written `parameter as label`, in `{}` since it's a list of pairs (D3), even of one:

```
proc heal(target Enemy, amount Int, times Int) void
    labels {amount as by, times as times};
    target.hp = _ + amount * times;
    return void;
end

heal(goblin, by: 10, times: 2);
```

A labelled argument is always written with its label (D6). Whether Flint takes Wax's `defaults` line too is still open.

**Weighed.**
- The label in the parameter list, before the parameter's name, as Swift writes `by amount Int`, which the design
  session recommended. Everything about a call stays on one line, but a long list of labels crowds it, and the design
  session's reason against `{}`, that a `labels` line would stretch what D3 has `{}` hold, doesn't stand: it's a list
  of pairs, and a list may hold one.

**Why this won.** The first line stays short, several labels read clearly on a line of their own, and Flint and Wax
declare labels alike.

**Tankun's words.** His reply pasting the design session's first example, saying `{}` wouldn't be stretched since a
list can hold several or one, has code, then, asked "Since you're defending it: go with Wax's way, a `labels {…};`
line under the first line?", the owner chose: "Y"

(D10 adds the `return void;` its example first left out.)

## D10. Every procedure ends with a `return`, `return void;` when it gives nothing

2026-12-05.

**Chosen.** A procedure's last statement is a `return`, so one that gives nothing ends with `return void;`, as D2's
`main` does. Leaving it off is refused, with the line added as the fix (D6).

```
proc heal(target Enemy, amount Int) void
    labels {amount as by};
    target.hp = _ + amount;
    return void;
end
```

**Weighed.**
- Letting a procedure that gives nothing end without one, as Go does. Two ways to end the same procedure, against D6.

**Why this won.** Every procedure ends the same way, and where it gives back what it gives is always written.

**Tankun's words.** "You forgot return void", "Should no labels proc be able to have defaults?", then, asked "every
procedure ends with `return`, a void one with `return void;`. Log that?", the owner chose: "Y"

(Changed by D33: a procedure that gives nothing ends at its `end`, with no `return`.)

## D11. Labelled parameters can have defaults, on a `defaults {…};` line

2026-12-05.

**Chosen.** As in Wax (Wax D42), a `defaults` line right after `labels` gives a value for a labelled argument a call
leaves out, written as the call would write it:

```
proc heal(target Enemy, amount Int, times Int) void
    labels {amount as by, times as times};
    defaults {times: 1};
    target.hp = _ + amount * times;
    return void;
end

heal(goblin, by: 10);
```

- **Only a labelled parameter can have one,** since leaving out an unlabelled argument would make the rest ambiguous:
  with defaults on both of `move(who Enemy, x Int, y Int)`'s numbers, `move(goblin, 5)` could be giving either. So a
  procedure with no labels has no defaults.
- **A default is a plain value,** worked out when the program is built, as Wax's are.
- **By D6, a call that writes a default's own value as it is gets refused,** as `heal(goblin, by: 10, times: 1)`, with
  leaving it out as the fix. A name, as `times: n`, is never refused, since it could hold anything.

**Why this won.** Calls leave out what they usually don't change, and D6 keeps one way to write each call.

**Tankun's words.** On defaults, asked "Go with that?", the owner chose: "Y"

## D12. `import name;` brings in a module, and `module::name` reaches into it

2026-12-05.

**Chosen.** A module is a named collection of code, as Go's packages are. `import std;` says a file uses `std`, and
`std::print(…)` reaches the `print` inside it. Modules are reached with `::`, never `.`:

```
import std;

std::print("Hello, World!#{newln}");
```

**Weighed.**
- `.`, as Go writes `fmt.Println`. It would look like calling a method on a value named `std`.

**Why this won.** `::` already means "inside this named thing", as Wax reaches into a group (Wax D110), and two
modules' `print`s never clash, since a call always says whose it is.

**Tankun's words.** "What is a module", then, asked "So: `import name;` brings in a module, and `module::name` reaches
into it, with `.` never used for modules.", the owner chose: "Y"

## D13. `.` goes more specific, and a method is called with the exception `.#`

2026-12-05.

**Chosen.** `.` always goes from something to a part or a kind of it, and what follows tells which:

```
// a field, a part of the value
goblin.hp

// a kind of proc: a first line, its result type after the ()
proc.main() void
```

A method isn't a part or a kind of its value: it's something done to it. So, as D3 marks a bracket doing another job,
a method is called with `.#`:

```
goblin.#hit(5);
xs.#add(4);
```

So `void` on `proc.main() void` is what tells a first line from a call (D2), and `.#` tells a method from a field or a
kind.

**Weighed.**
- `goblin.hit(5)` with no mark, reading `.` as "which one": the `hit` that belongs to goblin's type. The design
  session recommended it, first because `#` should stay rare, which text's `#{…}` (D3) already isn't.
- A symbol of its own for methods, as Lua's `:`. Just tried it and went back to `.` (Just D9, D10).

**Why this won.** `.` keeps one meaning, and a method call says it's one, as every other exception in Flint does.

**Tankun's words.** "Bro, the comment rule", "Is a meth really more specific?", "`goblin.#hit(5)`
exception?", "text filling is definitely not rare", then, asked "Go with `goblin.#hit(5)`?", the owner chose: "Y"

(Changed by D37: a method is called with `|>`, not `.#`.)

## D14. An unused name is refused, and `unused` marks one on purpose

2026-12-05.

**Chosen.** As in Go and Wax (Wax D2, D3), a name that's made and never read is refused, and so is an `import` never
used. `unused` marks a name that's never read on purpose, and reading it later is refused:

```
unused saved Int = save();
```

Go's `_` as a name that throws a value away goes, so `_` keeps D8's one meaning, the current value of what's changed.

**Weighed.**
- Go's throw-away `_`. `_` would mean two things (D8).

**Why this won.** A value thrown away is thrown away on purpose and says so, and `_` means one thing.

**Tankun's words.** On `unused`, asked "Go with that?", the owner chose: "Y, now mutability?"

## D15. A name changes only if it's made `mut`, and a `mut` name must change

2026-12-05.

**Chosen.** As Wax has it (Wax D2, D135, D162):
- **A name can't change unless it's made with `mut`:**

```
mut count Int = 0;
count = _ + 1;
limit Int = 10;
```

  `limit = 11;` is refused.
- **A `mut` name that's never changed is refused,** with removing `mut` as the fix.
- **A name made without `mut` can't change anywhere inside either:** its fields and items stay as they are, so
  `limits.max = 5;` is refused when `limits` isn't `mut`.
- **Go's `var` goes,** since `mut` and its absence cover both. What becomes of Go's `const`, a value fixed when the
  program is built, is still open.

**Weighed.**
- Go's way, every `var` changeable and only a `const` fixed. A name a reader thinks fixed can change anywhere.

**Why this won.** What can change says so where it's made, and what's fixed is fixed all the way in.

**Tankun's words.** On mutability, asked "Go with Wax's way?", the owner chose: "Y"

## D16. `baked` makes a name known when the program is built, replacing Go's `const`

2026-12-05.

**Chosen.** A `baked` name is baked into the program when it's built: its value must be worked out then, or it's
refused, and like every name without `mut` it never changes (D15). Its type is written, as every name's is (D7):

```
baked max_items Int = 3;
unused bag Array[Text, #len: max_items] = {"a", "b", "c"};
```

Only a `baked` name can be used where a value must be known when building, as an array's `#len:`. A plain fixed name
never can, even when the compiler happens to work it out early, so whether a program builds never depends on how
clever the compiler is. It isn't a second way to make a fixed name (D6): a plain one might be worked out early, and a
`baked` one must be.

**Weighed.**
- No word, every plain fixed name worked out early where it can be, as the design session first recommended. "Might
  be" and "must be" known when building are different promises.
- `const`, Go's word, short for "constant". Every name without `mut` is already constant (D15), so it wouldn't say
  what's special.
- `comptime`, as Zig has it, and `stone`, from "set in stone". Flint doesn't theme its syntax after its name.

**Why this won.** It says what it promises: put into the program when it's built, and there for good.

**Tankun's words.** "They're different, though. One is might be `const` depending on optimization, and one is must
be `const`", "Why is it named `const`", "So, like it's locked, right? Can't go away, can't change, known at comp. Any
words for that?", then, asked "Go with `stone`?", the owner chose: "We don't theme syntax. We could just use
`baked`...?"

(Replaced by D17: the mark is `comptime`, written on the value.)

## D17. `comptime` marks a value worked out while the program is built

2026-12-05.

**Chosen.** `comptime` in front of a value means it's worked out while the program is built, replacing D16's
`baked` on the name. It can call procedures, which then run while building, as Zig's `comptime` does; if anything it
reaches can't run then, the program doesn't build, and says why. The name holding it is an ordinary variable:

```
size Int = comptime grid_width() * grid_height();
table List[Int] = comptime make_table();
mut score Int = comptime start_score();
```

- **`comptime` marks the value, not the name.** A name counts as known while building only when its value is
  `comptime` and it has no `mut`, so it can never change: `size` can be an array's `#len:`, while `score`, which can
  change while running, can't.
- **Only such a name can be used where a value must be known while building.** The compiler may still work anything
  out early on its own; `comptime` is the promise.
- **Not the rest of Zig's `comptime`:** types aren't values, and no procedure makes a type, so generics stay in `[]`
  (D3).

**Weighed.**
- `baked` on the name (D16). It says where the result ends up, not that the code runs early, and it marks the name
  where the promise is about the value.
- Zig's `comptime` in full, with types as values and procedures that make types. A second way to write generics
  (D3, D6), and the hardest part of Zig to read.

**Why this won.** It says what happens, the code runs while building, right where it happens, and it gives build-time
values from real calculations, as lookup tables, sizes from formulas, and mistakes caught before the program runs.

**Tankun's words.** "Wait, should we have Zig comptime? What even is it?", "How do you make a const in Zig", "Lol,
accurate `const`", "Wait, what even is the diff between `var` and `const` in math", "Lol, we call it `immutable
variable` and `mutable variable`", "We could just do `table = comptime makeTable(); for `baked``, then? We won't take
the full comptime, though", "No, like `table = comptime make_table();` instead of `baked table`", "What's more
accurate? `comptime` vs `baked`", his reply laughing off the design session's line on clipped words, "No, I meant `proc` is shortened in Wax
roo", "There was never a clipping rule, lol. I just mentioned that I don't like `ret`", "`table List[Int] = comptime
make_table()`
What is this for? A perf boost?", "Oh, so instead of letting CyborgPL's Precog handle it, you just demand it? Cool",
"What is `comptime`'d? The val or tne binding", then, asked "So `comptime` marks the value, and "usable where a value
must be known ahead" follows from a `comptime` value plus no `mut`.", the owner chose: "Y"

(Changed by D18: written `ctm`, at the start of the statement.)

## D18. `ctm` at the start of a statement, in place of `comptime` on the value

2026-12-05.

**Chosen.** The mark that a value is worked out while the program is built (D17) is written `ctm`, short for "compile
time", as `rustc` is the Rust compiler and C's `struct tm` holds a time, and it starts the whole statement:

```
ctm size Int = grid_width() * grid_height();
ctm table List[Int] = make_table();
ctm mut score Int = start_score();
```

It reaches the whole statement, so the whole value is worked out while building; a statement whose value mixes
build-time and run-time parts is written as two. Everything else D17 says stands: `size` and `table` can be used where a
value must be known while building, and `score`, which is `mut`, can't.

**Weighed.**
- `comptime` in front of the value (D17). A word in front usually reaches only the next thing, as `-a * b` does, so
  `comptime grid_width() * grid_height()` reads as marking only `grid_width()`.
- `ctm` on each part of a value, as `ctm grid_width() * ctm grid_height()`. Two marks saying one thing (D6).
- `comptime` at the start of the statement. Long to read at the head of a line.

**Why this won.** Where the mark reaches is plain, and it's short at the start of the line it marks.

**Tankun's words.** "Let me see `ctm` (from `rustc` whichs mean Rust Compiler -> compile, and C's `tmval` if that
even exists, meaning time) replacing `comptime`", "`size Int = ctm grid_width() * grid_height();` or `size Int = ctm
grid_width() * ctm grid_height();`", "It feels weird, though.", then, asked "Is that the weird part, and does this fix
it?", the owner chose: "If we're going with that, I think we'll need `ctm` now. Since, `comptime` is pretty long to
read"

## D19. One required layout: Wax's spacing, and imports sorted at the top

2026-12-05.

**Chosen.** By D6 a program has one layout, and any other is refused, with the tidied line as the fix; the editor puts
it right as it's typed, as Wax's does (Wax D196). The layout is Wax's (Wax D63), with Flint's own parts:
- **One space around operators and after `,` and `:`,** as `a + b`, `{1, 2, 3}` and `by: 10`.
- **No space inside brackets,** as `heal(goblin, by: 10)`, and none before `;`.
- **Four spaces indent each block,** and nothing is left at a line's end.
- **At most one blank line in a row.**
- **Imports come first in a file, one to a line, sorted A to Z, with exactly one blank line after them:**

```
import json;
import std;

proc.main() void
    std::print("Hello, World!#{newln}");
    return void;
end
```

**Weighed.**
- Go's way, any layout accepted and `gofmt` tidying it afterwards. Two layouts of one program, against D6.

**Why this won.** Every Flint file looks the same, and nobody spends a thought on layout.

**Tankun's words.** "What about `import` ln spce", then, asked "Go with that, along with Wax's spacing rules?", the
owner chose: "Y, also funnily? Should std just take Go's, and change some things?"

(Added by D25: a bracket that belongs to a name comes right after it, with no space.)

(Changed by D35: there are no `;` to space.)

## D20. Go and Flint packages build together, each marked in the manifest

2026-12-05.

**Chosen.** Flint's compiler builds packages of two dialects, Go and Flint, and a project's manifest says which each
package is. A package, a folder as in Go, is one dialect throughout, never mixed. Go's standard library stays as it
is, in the Go dialect, and so does every Go library, all usable from Flint.

Where values cross from Go into Flint, they're copied, so nothing on Flint's side is ever shared (D1), as a Wax host's
values cross its doors as copies (Wax D15). What Go's `nil`, errors and interface values become when they arrive is
decided with Flint's own versions of them.

**Weighed.**
- Taking Go's standard library and changing it into Flint, which the design session recommended. Years of work, and
  every other Go library would still be out of reach.
- A dialect marked per file. A package mixing two sets of rules.

**Why this won.** Flint can use everything Go has from the start, as Kotlin does Java's and TypeScript JavaScript's,
and the rules for crossing between them are in one place, the boundary.

**Tankun's words.** "Or we let the manifest mark which file is which dialect, Go or Flint", then, asked "Go with
dialects per package, marked in the manifest?", the owner chose: "Y"

## D21. Failures, as Wax has them, in place of Go's error values

2026-12-05.

**Chosen.** Flint takes Wax's failures (Wax D44 and the decisions after it, handlers included), in place of Go's error
values checked by hand:

```
proc load_level(name Text) Int ! {not_found, broken}
    fail not_found;
end

level Int = load_level("cave") ?? 1;
```

- **A procedure lists the failures it can give** after `!`, in `{}` since it's a list (D3), and `fail` gives one.
- **A caller handles each one, or the program doesn't build:** `??` for a fallback, `otherwise` to handle each case
  by name, and handlers, groups of named ways to handle failures, reached as `?? _::start_over` (D22).
- **At the boundary (D20),** a Go function giving `(T, error)` arrives in Flint as a procedure that can fail with one
  failure, `go_error`, carrying Go's message.

**Weighed.**
- Go's `if err != nil` after each call. An error can be left unchecked, and nothing says so.

**Why this won.** Nothing can fail without the program saying what happens then.

**Tankun's words.** As in D23.

## D22. `_` is the one assumed from where it stands

2026-12-05.

**Chosen.** `_` means what it means in Wax (Wax D179): the one assumed from where it stands, allowed only in these
places, each with one direction to look, and refused anywhere else:

| Where | What `_` assumes |
|---|---|
| On the right of a change | the current value of what's changed (D8) |
| Before `::`, right after a call | the handler group for that call (D21) |
| Declaring a member inside a group | the group it's inside |

It's never in a type's place, since Flint writes every type (D7).

**Why this won.** Handlers need `_` for their group, and with one meaning, the one assumed, every use reads alike.

**Tankun's words.** As in D23.

## D23. Handling written once stays in place; handling used twice must be a handler

2026-12-05.

**Chosen.** Each way of handling a failure has one home (D6):
- **The same handling written twice must become a handler.** When two calls to one procedure handle one of its
  failures with exactly the same code, the second is refused, with making it a handler member as the fix.
- **A handler member used only once must be written in place,** as a `??` or `otherwise` at that call, and is refused
  otherwise.

"Exactly the same code" is compared as written, and D19 makes layout the same everywhere.

**Why this won.** Handlers are for sharing handling, so handling lives in place until it's shared, and once it's
shared it lives in one handler.

**Tankun's words.** On failures, "If so, we'll need an umbrella rule for `_`. Which is fine'", "Wait, how do we force
them to use handlers when can?", then, asked "Go with that, along with failures and the widened `_`?", the owner
chose: "Y"

## D24. No `nil`: "might not be there" is a `Maybe`

2026-12-05.

**Chosen.** Flint has no `nil`, as Wax has none (Wax D38): a name of a type always holds a real value of that type.
Where a value might not be there, its type is `Maybe[T]`, a `one_of` with two cases, `Maybe.none` and `Maybe.some`,
holding the value. It's read with `??` or `match`, so it's never used without saying what happens when it's empty:

```
proc find(name Text) Maybe[Enemy]
    return Maybe.none;
end

boss Enemy = find("Gob") ?? default_boss;
```

`Maybe.none` is the none kind of `Maybe`, as `.` goes to a kind (D13). How a case's values are written, as
`Maybe.some` holding its value, is still open.

At the boundary (D20), a Go pointer that can be `nil` arrives as a `Maybe`, and a Go `nil` slice or map arrives empty,
as Go itself treats it.

**Weighed.**
- Go's `nil`. Using one crashes the program while it runs, with nothing on the page to warn of it.

**Why this won.** A missing value can't crash a program, because it can't be used without saying what happens.

**Tankun's words.** "`Maybe.none`?", then, asked "Go with no `nil`, and `Maybe` with `Maybe.none` and
`Maybe.some`?", the owner chose: "Y"

## D25. A record's or a case's values are written `Type{name: value}`, a list of pairs

2026-12-05.

**Chosen.** A value of a record, or of a `one_of`'s case, is written with its type and then its values as
`name: value` pairs in `{}`, as Go writes a struct:

```
goblin Enemy = Enemy{name: "Gob", hp: 30};
found Maybe[Enemy] = Maybe.some{value: goblin};
```

- **It's a list of pairs, which is list-like (D3),** the same shape as `defaults {times: 1};` (D11) and
  `labels {amount as by};` (D9).
- **A bracket that belongs to a name comes right after it, with no space,** as `heal(goblin)`, `List[Int]` and
  `Enemy{…}`; a list after `=` has its space, as `xs List[Int] = {1, 2};`. D19 gains this line.

**Why this won.** `{}` holds the contents of every value written out, a list's items, a record's fields and a case's
values, and it's how Go already writes them.

**Tankun's words.** "What?", "No space?", "Is it a lisr-like holding?", then, asked "Go with
`Enemy{name: "Gob", hp: 30}`?", the owner chose: "Y"

## D26. Requirements are declared with `requi`, and a type meets one only by saying so, on either side

2026-12-05.

**Chosen.** What Go calls an interface, Flint declares with `requi`, listing the methods a type must have, as Wax's
requirements do (Wax D167, D168). A type meets one only by saying so with `meets`, and the compiler checks there that
it has every method:

```
requi Scored
    proc score(item ?Self) Int;
end

record Player
    meets {Scored};
    kills Int;
end
```

- **`meets` can be written on either side:** on the type, or where the requirement is declared, as `File meets
  {Reader};`, so one team can fit another team's type to its requirement without touching that type's code, as Go's
  silent interfaces allow, and as Just found for big teams (Just D6).
- **Go's interfaces, from the Go side (D20),** count as requirements their Go types already meet, so `io.Reader` keeps
  working.

Whether a requirement can be a value's type, as Go's interface values are, is still open.

**Weighed.**
- Go's silent matching, where any type with the right methods counts. Nothing says what a type meets, and a misspelt
  method quietly stops it counting.
- `meets` only on the type. Every new requirement would mean asking the team that owns a type to change it.
- The full word `requirement`, as Wax has it.

**Why this won.** What a type meets is always written and checked, and teams stay as free of each other as in Go.

**Tankun's words.** "Wait, I swear, there was something about multi team flexibility?", "Show me `requi`", then,
asked "Go with that?", the owner chose: "Y with `requi`"

(Settled by D27: a requirement can be a value's type.)

## D27. A requirement can be a value's type

2026-12-05.

**Chosen.** A requirement (D26) can be a value's type, as Go's interfaces are: the value is anything that meets it.

```
proc read_all(source Reader) Text
    return source.#read();
end
```

- **There's no empty one:** a value of a requirement's type always holds a real value (D24).
- **What's inside is found out only with `match`,** where a wrong guess falls to the next case, never with a cast
  that crashes when it's wrong, as Go's `x.(File)` does.

**Weighed.**
- Requirements only limiting generics, as Wax and Just have them (Just D6). Flint couldn't hold the `io.Reader`s,
  `io.Writer`s and errors Go's side passes around (D20).

**Why this won.** Go's library works from Flint as it's written, and the two ways Go's interface values crash are gone.

**Tankun's words.** On requirements as values' types, asked "Go with requirements as value types?", the owner chose:
"Y"

## D28. Flint's own `std`, and Go's packages imported with `import.go`

2026-12-05.

**Chosen.**
- **Flint has its own `std`, written in Flint,** with Flint's spellings, failures (D21) and `Maybe` (D24), as
  `std::print`. It's mostly a thin layer over Go's library, reached across the boundary (D20).
- **A package's dialect is the dialect its own code is written in** (D20). `std` and a program's own packages are
  Flint; `fmt`, `os` and the rest of Go's library are Go. Importing a Go package doesn't make a Flint package Go.
- **A Go package is imported with `import.go`,** "a Go kind of import" (D13), so a file shows where it reaches Go
  directly, where values are copied and Go's spellings appear. Its names keep Go's spelling. Calls need no mark of
  their own, since the imports show the module is Go. D19 sorts them with the rest, by module name:

```
import.go fmt;
import std;

std::print("hi#{newln}");
fmt::Println("hi");
```

**Weighed.**
- Go's library reached with a plain `import`. The boundary, where values are copied and Go's errors and `nil`s are
  turned into Flint's, wouldn't show.

**Why this won.** Everyday Flint reads as Flint, and the places it reaches into Go say so where they start.

**Tankun's words.** "Wait, so our print would be `fmt::Println`?", "Wait, so what does that file get marked? Go or
Flint dialect", "So, should we have another for that kind of import?", then, asked "Go with `import.go`?", the owner
chose: "Y"

## D29. `pub` marks what's public; everything else stays in its package

2026-12-05.

**Chosen.** A name that can be used from other packages is marked `pub` where it's declared, as Rust writes it;
everything else is private to its package:

```
pub proc heal(target Enemy, amount Int) void
    target.hp = _ + amount;
    return void;
end
```

Names reached through `import.go` keep Go's spelling (D28), its capital letters included, since they're Go's.

**Weighed.**
- Go's way, a capital first letter making a name public. Flint's types are capitalised and its names aren't, so a
  capital already says "type".

**Why this won.** Being public is said with a word where the name is declared.

**Tankun's words.** On public names, asked "Go with `pub`?", the owner chose: "Y"

## D30. Names are lowercase words joined by `_`, and types capitalised words run together

2026-12-05.

**Chosen.** Flint takes Wax's convention (Wax D24), as Tankun's sketches already write it:
- **A name is lowercase words joined by `_`:** `make_table`, `grid_width`, `max_hp`.
- **A type is capitalised, its words run together with no `_`:** `Enemy`, `List`, `HitPoints`, so a capital always
  means a type.
- **Only `a` to `z`, `A` to `Z` and digits, starting with a letter;** `_` is never at a name's start or end, nor two in
  a row.
- **Names from Go, through `import.go`, keep Go's spelling** (D28, D29).

By D6 any other spelling is refused, with the fixed one as the fix. Where a type's words split is the writer's:
`HitPoints` and `Hitpoints` are two different names, since nothing can tell a word without knowing English.

**Weighed.**
- A type as one capital and lowercase after it, as `Hitpoints`. Checkable, but long names read badly, as
  `Httprequesthandler`.
- A type's words joined by `_`, as `Hit_points`. Checkable, but unlike types anywhere else.
- Checking a type's words against a dictionary. Game words, acronyms, names and other languages would be refused,
  splits are ambiguous, as "Therapist" splits validly as "The rapist", and a program could stop building when the
  dictionary changed.

**Why this won.** A name and a type never look alike, and every rule in it can be checked without a dictionary.

**Tankun's words.** "Can they spell it `Hitpoints` legally?", "Or just check it against a database?", then, asked
"Go with Wax's convention as it is?", the owner chose: "`The rapist` hahahaha
Crazy example, lol. 
So, yes"

## D31. Counting is a three-part `for {…}`; going through a collection is `for_each`

2026-12-05.

**Chosen.**
- **A counting loop has three parts, in `{}`:** a name made once at the start, a condition checked before each pass,
  and a change made after each pass, as Go's `for i := 0; i < 3; i++`:

```
for {mut i Int = 0, i < 3, i = _ + 1}
    std::print("#{i} ");
end
```

  `{}` holds the three as a list (D3); they run at their set times, since `{}` never meant "never runs". The change is
  `i = _ + 1` (D8), so `i++` doesn't exist.
- **There's no simpler counting form,** as Go's `for i := range 3`, so counting has one way (D6).
- **Going through a collection is `for_each`,** since a map has no positions to count through. Its form is decided
  next.

**Weighed.**
- A simple counting form too, with the three-part form allowed only where it can't be used, as the design session
  recommended. Two forms where one does.

**Why this won.** Counting has one form, and walking a collection has its own, for what counting can't reach.

**Tankun's words.** "Wtf is `for i := 0; i < 3; i++ {
	fmt.Print(i, " ")
}`", "So, in Flint (`{}` never meant never ran, right?)

```
for {mut i Int = 0, i < 3, i = _ + 1}
    std::print("#{i} ")
end
```", "Or should there just be no simple form?", then, asked "Go with that, and design the "each item" form next?",
the owner chose: "Going in could be something like `for_each`"

## D32. Four brackets: `<>` for a generic's types, `[]` for labelled settings and positions

2026-12-06.

**Chosen.** Flint has four brackets, each with one job, changing D3:
- **`<>` holds a generic's types:** `List<Int>`, `Array<Text>`. D19's required spacing tells it from `<` and `>`:
  `a < b` has spaces, and `List<Int>` none.
- **`[]`, right after something, narrows it down by labelled values,** and nothing goes in it without a label:
  - after a type, which kind of it, as `Array<Int>[len: 10]`;
  - after a value, which part of it, as `xs[pos: 2]`.
- **`()` is a procedure's (D5), and `{}` holds list-like contents (D3).**

```
unused mut xs Array<Int>[len: 10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
xs[pos: 2] = _ * _;
```

`#len:` (D3) becomes plain `[len: 10]`. `#` stays for text's `#{…}` (D3) and grouping's `#( )` (D5). Whether
positions count from 1, as `pos:` does in Wax, or from 0, is still open.

**Weighed.**
- `[]` for generics only (D3), with `#[pos: 1]` reaching into a list as an exception, which the design session
  recommended. Reaching into a list is among the commonest things a program does, and it would always carry a mark.
- A method, as `names.#idx(pos: 1)`. Changing an item would need a second method, as reading and changing couldn't
  share a form.

**Why this won.** Every bracket has one meaning, and the two commonest exceptions go.

**Tankun's words.** "`names[1]`, generic?", "I thinkyou forgot `pos`/`offset` (dep on what we pick)", "Or just make
it a meth? Like `names.idx(pos: 1)`?", "Or do we have 4 brackets, `[]`, `()`. `<>`, `{}`? We're already strict in
spacing.
So...

```
proc double(a Int) Int
    a * 2;
end

proc.main() void
    unused mut xs Array<Int>[len: 10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    xs[pos: 2] = _ * _;
end
```", "What's the umbrella rule for `[]`?", then, asked "The rule that keeps it from bending: **nothing goes in `[]`
without a label.**", the owner chose: "I think <> would probably be better

```
proc double(a Int) Int
    return a * 2;
end

proc.main() void
    unused mut xs Array<Int>[len: 10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
    xs[pos: 2] = _ * _
    return void
end
```

Wait a minute, `main` doesn't need `void`, meth already has `#`"

(Changed by D34: a type's settings go in `{}`, so `[]` only reaches into a value.)

## D33. No `void`: a procedure with no result type gives nothing and ends at its `end`

2026-12-06.

**Chosen.**
- **A procedure with no result type written gives nothing,** and `void` is gone, changing D2. D2 wrote `void` on
  every procedure because `proc.main()` needed it to tell it from a method call; since D13 calls methods with `.#`,
  nothing does.
- **It ends at its `end`.** A bare `return;` as its last line is refused, as in Wax (Wax D68, from Unio D57), changing
  D10; one earlier on, to leave early, is fine. A procedure with a result still ends with `return value;`.

```
proc double(a Int) Int
    return a * 2;
end

proc.main()
    unused mut xs Array<Int>[len: 10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    xs[pos: 2] = _ * _;
end
```

**Weighed.**
- A bare `return;` at the end of every procedure that gives nothing, keeping D10 whole. It repeats what `end` says.

**Why this won.** Nothing written means nothing given back, and `return` appears only where it does something: giving
a value, or leaving early.

**Tankun's words.** "No return, or bare?", then, asked "So, changing D10:", the owner chose: "Y"

## D34. A type's settings go in `{}`, and `[]` only reaches into a value

2026-12-06.

**Chosen.** Changing D32:
- **A type's settings are written in `{}` after it,** in a type's place: `Array<Int>{len: 10}`. They're a list of
  pairs, so list-like (D3), as a record's values (D25) and a procedure's defaults (D11) are. Where it stands tells a
  type's settings from a value: after a name, in a type's place, it's settings; after `=`, it's a value.
- **`[]` has one job, reaching into a value,** always with a label, as `xs[pos: 2]`.

```
unused mut xs Array<Int>{len: 10} = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
xs[pos: 2] = _ * _;
```

**Weighed.**
- `[]` narrowing down both a type and a value, as `[len: 10]` and `[pos: 2]` (D32), which the design session
  recommended keeping, since `Type{…}` would otherwise mean a value in one place and a type's settings in another.
  D3 only says `{}` holds something list-like, and settings are.

**Why this won.** Every bracket has a single job, and `{}` keeps D3's one idea.

**Tankun's words.** "```
proc.main() void
    unused mut xs Array<Int>{len: 10} = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
    xs[pos: 2] = _ * _
    
end
```

instead? So, `[]` would have one job", "We only said `{}` was list-like.", then, asked "Go with that, changing D32?",
the owner chose: "Y"

(Replaced by D38: a type's settings go back in `[]`, as D32 had them.)

## D35. No `;`: a statement ends at its line, and carries on as Go's does

2026-12-07.

**Chosen.** Flint has no `;`, replacing D4. A statement ends at the end of its line, as in Go, unless the line ends
with something that can't end a statement, an operator, a `,` or an open bracket, and then the next line carries it
on, Go's own rule:

```
total Int = first_round + second_round +
    third_round
heal(goblin,
    by: 10)
```

**Weighed.**
- A `;` ending every statement (D4). Long statements wrap freely, but every line carries a mark Go itself dropped.

**Why this won.** Lines read as Go's do, and Go's carry-on rule is already known to every Go programmer.

**Tankun's words.** His newer sketch, with no `;` in it, has code, "let's check them", then, asked "Go with no `;`,
and Go's carry-on rule?", the owner chose: "Y, maybe we should change to `let mut total Int` and `let total Int`"

## D36. No `let`: a written type already shows where a name is made

2026-12-07.

**Chosen.** Making a name stays as D7 and D15 have it, with no `let` in front: the type written after the name is
what shows a name is being made, so a line that makes one and a line that changes one never look alike:

```
total Int = 5
mut count Int = 0
total = 6
```

**Weighed.**
- `let total Int` and `let mut count Int`, as Rust writes them, which the design session leaned towards, so every new
  name would start at the line's left edge with the same word. The written type already says it.

**Why this won.** Making a name is shown once, by the type, and nothing says it twice.

**Tankun's words.** "Y, maybe we should change to `let mut total Int` and `let total Int`" (quoted in D35), then,
asked "Go with `let`?", the owner chose: "`total Int = 5`
You already see this is decl"

## D37. Methods are called with `|>`, narrowings stay, and the program starts at `proc.main`

2026-12-07.

**Chosen.**
- **A method is called with `|>`,** its value first, replacing D13's `.#`: a method's first parameter is the value it
  works on, as in Wax (Wax D164), so `goblin |> hit(5)` calls `hit` with `goblin` and then `5`. Methods chain left to
  right while each gives its value back: `goblin |> hit(5) |> heal(2)`.
- **By D6, a method is always called with `|>`, and a procedure not declared in a type always with a plain call,** as
  `heal(goblin, by: 10)`.
- **Narrowings stay,** so a procedure can have kinds, as `hit.crit`, called `goblin |> hit.crit(5)`, which
  `goblin.#hit.crit(5)` made unreadable.
- **A program starts at `proc.main`,** the main kind of procedure, with no `()`, since an empty `()` would only make
  its first line look like a call, and no `pub`, since nothing calls or imports it.

```
proc.main
    mut goblin Enemy = Enemy{name: "Gob", hp: 30}
    goblin |> hit.crit(5)
    std::print("#{goblin.hp}#{newln}")
end
```

**Weighed.**
- No narrowings, as Tankun's newer sketch first had it, to avoid `goblin.#hit.crit()`. Variants of a procedure would
  become unrelated names, and `import.go` and Wax's handler groups would need new forms.
- `pub proc main`, as Go writes `func main`, an ordinary procedure named `main`.

**Why this won.** A method's value comes first and reads left to right, narrowings keep "a kind of" in names, and
the program's start is marked as what it is.

**Tankun's words.** "Pros vs cons", "Hm, meth would still need `#` either way", "Honestly? I just dropped them
because `goblin.#hit.crit()` looks diabolical.
But that could be fixed with `goblin |> hit.crit(5)`", "If so, we'll have to look at fn main again", then, asked "Go
with that?", the owner chose: "Y"

## D38. `[]` describes which one: a type's settings, or a value's part, always labelled

2026-12-09.

**Chosen.** Back to D32's `[]`, replacing D34: right after something, `[]` describes which one exactly, by labelled
values, and nothing goes in it without a label:
- **after a type, which kind of it:** `Array<Int>[len: 3]`;
- **after a value, which part of it:** `xs[pos: 1]`.

A generic's types stay in `<>`, so lists and arrays are `List<Int>` and `Array<Int>[len: 3]`. The whole list is just
its name, `xs`, and on the right of a change `_` is whichever the left side names, the whole list or one item (D8):

```
mut xs List<Int> = {3, 2, 1}
xs[pos: 1] = _ * _
unused bxs Array<Int>[len: 3] = {1, 2, 3}
```

**Weighed.**
- `{len: 3}` for a type's settings (D34), so `[]` would only reach into a value. A type's settings describe which
  kind, as a position describes which item, so they share one meaning.
- `[] Int`, `[3] Int` and `[Text] Int`, with `[]` as "what you give, to get a value out". Shorter, but a list,
  an array and a map would each be spelled unlike any other generic type.
- `__` for `_[pos: 1]`. `_` already names whatever the left side of a change names.

**Why this won.** `[]` describes, `<>` holds a generic's types, and a list's type reads as every other generic's does.

**Tankun's words.** His revision, has code, then "Oh wait, what does `xs[pos: 1] = _ * _` do?", "Jeez, I feel like I
was on meth. Not method this time, lol", "How do you use the entire ls?", then, after the design session's answer, with
these brackets still the open question, the owner chose: "Y"

## Open

- **Whether any procedure with no parameters drops its `()`,** as `proc.main` does (D37).
- **What `mut` means for a method's value under `|>`** (D37), as Wax's `mut` first parameter.
- **Whether positions count from 1 or 0** (D32).
- **The manifest** (D20).
