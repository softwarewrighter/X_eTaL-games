# Asks for X_eTaL

Features the games need that X_eTaL does not have yet, and bugs the
games uncovered. This repo does not change X_eTaL: each ask is filed
here (and taken to `../X_eTaL`), the game uses the workaround noted
below or waits, and the workaround is removed when the ask lands in a
release this repository builds (`XETAL_COMMIT`).

Each entry: status (open, filed, landed, dropped), kind (feature or
bug), which game(s) need it, why, a minimal repro or example, and the
workaround in use.

| Status | Kind | Ask | Games | Workaround |
| ------ | ---- | --- | ----- | ---------- |
| landed | feature | A terminal for interactive programs (the request: [`xetal-terminal-request.md`](xetal-terminal-request.md)), X_eTaL's saga 25 and its ask G1, released 2026-11-17 (abd0c42; its docs/terminal.md says how a page uses `xetal-play`). Landed and used by every page since 2026-11-17: a run that waits for a line and resumes (`xetal_play::Interactive`, D50), so the replay workaround is gone. What is still asked is the next row. No WASI build of `xetal` (decided upstream) | all interactive games | pages draw their own pane (printed lines, pictures, a line to type) over the resumable run; games use no screen control |
| filed | feature | A terminal pane a page can take (X_eTaL's G23, planned as its step 194: the pane moved out of `xetal-web` into a crate of its own, the live demo on it too): a crate with a Yew component that runs one program on the resumable run and shows it as X_eTaL's own terminal does, with screen control (`[]A_T`, `[]C_LS`, colors, single keys) and `[]S_HOW` pictures. At 8c49bd8 the pane is part of the live demo (`xetal-web`, with `xetal-webtui` for the shell), so a page outside X_eTaL cannot use it (details below) | every game; first the ones that would redraw a board in place (2048, falling blocks, sudoku, dungeon) | the page draws its own pane (lines printed, pictures, a line to type); no game uses screen control, so boards are printed again each turn |
| landed | feature | `[]G_RID` of numbers (still so at f823212): draw the numbers in the cells, and let a program choose the color scale (logarithmic, or a few fixed colors) (landed as `[]N_GRID`, with `[]S_CALE` choosing gray, heat or diverging colors, in bcdd353; unknown at 0b3b3be) | 2048, minesweeper (counts), any numeric board | still in use: boards of numbers are printed as text; pictures are used for character and 0/1 boards (moving 2048 and minesweeper to `[]N_GRID` is game work, not yet done) |
| landed | feature | A functional update (amend / "at"; still none at f823212): items of an array replaced at given positions, returning a new array (landed as `a_mend` in bcdd353: `(1 2 3 4 5) a_mend (1 3, 0 9)` works; unknown at 0b3b3be) | trek adventure, Star Trek (each wrote `l:u_pdate`), minesweeper, robot chase | still in use: a table of positions against indices (`l:u_pdate`); replacing it with `a_mend` is game work, not yet done |
| landed | feature | Local functions: a function defined inside a lambda (`n_ear := { t -> ... }`) and applied there (landed, X_eTaL's G4: a lambda's local function, `n_ear := { x -> x + t }` then `n_ear 3`, works at c58204b) | tic-tac-toe, Star Trek | kept by choice: tic-tac-toe's `l:n_ear` and Star Trek's helpers are documented functions of their libraries, not stand-ins |
| dropped | feature | Named dyadic trains (still so at f823212): `u:s_ign := [> - <]` is monadic only, so a dyadic fork must be written inline in a lambda (`{ t g -> t [< - >] g }`) (declined by X_eTaL, TR4: a named or quoted train is monadic; a dyadic one is a lambda) | guess, robot chase | the fork written inline |
| landed | feature | `p_ower` with a Bool count (still so at f823212) (a 0/1 condition), as other numeric places accept Truthy values (landed by X_eTaL's D128, G7: `(2 > 1) '{ x -> x + 1 } p_ower 5` is 6 at c58204b) | 2048 | removed 2026-11-15: 2048's turns are `(d m_ember? 2 4) 'r_ev_2 p_ower ...` |
| open | performance | `i_nner` on numeric matrices costs about 100 ns per multiply-add at 512b3ee: a 27 by 81 by 9 product (`units '+ '* i_nner onehot`) takes 1.9 ms (still so at 75e6a5c), so a solver doing it twice a round took 8.8 s on a hard sudoku | sudoku | the unit counts by selecting with a table and summing (`'+ r_/_2 U s_elect m`, 0.1 ms) |
| partly landed | performance | Reading numbers out of text is slow on long text (X_eTaL's G9): `n_umbers` on 3000 lines (30 KB) took 5.9 s, and `@ i_nclude< "coast.txt"` of a 228 KB file took 4 minutes, at 512b3ee and 75e6a5c. Re-timed at 0b3b3be (2026-11-17): `n_umbers` on 3000 lines (53 KB, 6000 numbers) is too quick to measure beside the read; `@ i_nclude<` of that 53 KB file alone takes 30 s, so the include is what stays asked (no step upstream yet) | capitals | data read from TOML (`[]L_IST`) and parsed one short string at a time (`'{ x -> f_irst n_umbers d_isclose x } e_ach list`: 21615 points in 74 ms) |
| landed | performance | `m_ember?` of a long vector against a long vector: 207360 cells against 20000 took 13 s (75e6a5c). Landed by d117449 (X_eTaL's G10, step 195: numbers and characters are hashed, with `=`'s answers); at 0b3b3be the same sizes take 0.06 s here | capitals | none needed; the map keeps its sorted cells and one `r_eplicate` per gap, which is not slower and is what its goldens were made with |
| open | performance | Star Trek's scripted game went from 15 ms (f823212) to 39 ms at 512b3ee (v0.1.0) and 42 ms at 75e6a5c; its terminal game from 16 to 41 ms, its page from 1059 to 1455 ms; other games unchanged or faster (tic-tac-toe 45 to 28 ms). Under the bench's 25 ms allowance, so not a gate failure | Star Trek | none |
| landed | feature | Numbers in data files: `[]L_IST` and `[]T_ABLE` give strings only, so a table of coordinates is written as strings and parsed in X_eTaL; X_eTaL's planned `.xtln` (Saga 37: a data-only notation of X_eTaL values) would carry numbers and matrices as they are (landed as X_eTaL's G12: `.xtln` files read with `[]X_GET` and written with `[]X_PUT`, steps 253 and 254; at c8ed0ab5) | capitals, stargazer | still in use: numbers as strings in TOML, parsed with `n_umbers` per item; moving the two games and their asset converters to `.xtln` is game work, not yet done |
| landed | bug | `[]T_ABLE` and `[]L_IST` read a path relative to the working directory, while `i_nclude<` reads one relative to the file that names it; a library reading its data works only when run from its own directory (75e6a5c) (landed as X_eTaL's QD9, data paths beside the program, in bcdd353: Atlas.xtl used from another directory reads its 200 places; fails at 0b3b3be; since b5587e34 the path is found beside the program, not the library that reads it) | capitals | none needed: the data files sit beside the programs |
| landed | feature | A clearer message for a half-written library: a file with bare helper functions and no `l:` name yet is taken for a program, and the error says only `user functions are named with u: (write u:h_elp)`; adding "or define an `l:` name to make this file a library" would point both ways (landed, X_eTaL's G14: the message now reads `write u:h_elp (the program's) or h:h_elp (a helper)`, at c58204b) | all | none needed |
| open | performance | Fast paths for a few array idioms the games lean on (one request, from the capitals map and the sudoku solver at 75e6a5c; requests, not defects, to weigh against X_eTaL's own plans): a join of boxed texts (raze: APL enlist, J `;`, K `,/`): none built in, and `'c_at r_/` on 242 texts takes 1.37 s; hashed membership and index-of: `m_ember?` 207360 against 20000 takes 13 s; mix (APL mix (up arrow)): boxed equal-length results to a matrix; linear text-to-number parsing (APL quad-VFI): `n_umbers` on 30 KB takes 5.9 s; a matrix-product kernel for `'+ '* i_nner` (1.9 ms for 27x81x9). The join has landed as `e_nlist` (it works at d1360677, and copies each item once; the games still use `t:j_oin`). Details: [the idioms](#fast-paths-for-idioms-the-games-use) | capitals, sudoku | `t:j_oin` (lib/Text.xtl: pairs, level by level, 90 ms); sorting and one `r_eplicate` for marking; numbers parsed one short string at a time; the sudoku's table selection |
| landed | bug | A comparison's result is a number in one place and a Bool in another (4952874): `0 + 0 < 1 2 3` is 1 1 1, and so is `q:n_um (5, 0 < 1 2 3)` with a library's `l:n_um := { (a, m) -> 0 + m }`; but `s := q:n_ew 5` with `l:n_ew := { z -> (z, 0 < 1 2 3) }`, then `q:n_um s`, stops with `type-mismatch: expected a number, found Bool` (the tuple a function returned carries Bool, and arithmetic refuses it) (landed by X_eTaL's step 095, G19: the repro prints 1 1 1 at c58204b) | maze (the blocks seen, a Bool vector in the state) | removed 2026-11-15: the maze's `l:s_een` gives numbers (`0 + seen`); tower defense's grass was ordinary code and stays |
| landed | bug | Type inference is not deterministic (4952874): running the same library twice can print two different types for one function, half the runs each; in tower defense `l:d_raw` came out as `(Any c, Any d, Num e, Num f, Num g) => (Float, Int, a, b, c, d, Int, e, Int, Float, f, g, Char) -> Char` or as `(Any c, Any d, Num e, Num f) => (Float, Int, a, b, c, d, Int, Int, Int, Float, e, f, Char) -> Char` (whether a field compared only with literals stays `Num` or becomes `Int`), so its type golden failed every other run. Repro: `for i in $(seq 12); do xetal run games/tower-defense/Defense.xtl \| md5; done \| sort \| uniq -c` at c93d5f5 (not yet reduced) (landed by X_eTaL's step 096, G20) | tower defense | removed 2026-11-15: `md m_od 2` is gone from tower defense's `l:d_raw`, whose type is the same on every run |
| landed | bug | `f_ormat<` refuses markup: since macro contracts (X_eTaL 57cff93, 2026-10-17; still so at 538537c) a text holding an SVG tag or a hex color stops with `error[unused-argument]: f_ormat< did not use rect of the text on its right`, though the word is written to the output; 43 of the 160 format texts here fail (repros and the cause in [Details](#f_ormat-refuses-markup)) (landed by d5ae66a, 2026-11-15, X_eTaL's G21: any text outside a format's braces is accepted; in use since the pin moved to 8c49bd8, where all 160 format texts here pass) | lib/Svg and every game that draws (asteroids, falling blocks, capitals, dungeon, lights out, maze, racer, raycaster, scroller, stargazer, tower defense) | none was needed: no text was rewritten |
| landed | feature | `xetal doc --out` over several programs listed the files by name alone, so eleven `play.xtl` looked the same in the sidebar (landed by 18d9aae, D129: grouped by directory; in use since the pin moved to d284a8c) | all | none |
| landed | bug | `xetal migrate` writes a library's bare helpers as `h:` but leaves the names inside `f_ormat<` templates (`"{f_ill j}"`) bare, so the migrated library fails (`unknown-builtin`) where the template is expanded (d284a8c) (landed by d5ae66a, 2026-11-15, X_eTaL's G22: migrate renames the helpers inside a template's braces too) | capitals, stargazer, lib/Svg | the names in the templates written h: by hand |
| landed | bug | A library that fails to parse is reported at the import as `error[not-exported]: x:m_sg is not defined by that library; it defines` (an empty list) instead of the library's own parse error (found at 512b3ee, still so at 75e6a5c; repro in [Details](#a-library-that-does-not-parse)) (landed, X_eTaL's G16: the import now reports the library's own error, `error[bad-quote]: ... at ./L.xtl:1:18`, at c58204b) | all (found writing the format macros) | `xetal FILE.xtl` on the library itself shows the real error |
| landed | bug | `t_able` and `i_nner` slower since the higher-order built-ins became kernels (X_eTaL saga 30): robot chase 1.7 times slower (26 to 44 ms) between 39938f3 and 70e129d; at f823212 it is 16 ms, shut the box 4 times and 2048 1.6 times faster than at 70e129d; numbers in [`bench.md`](bench.md) | robot chase, Star Trek, tic-tac-toe | none; `just bench` (in the gate) watches for slowdowns |
| landed | bug | An executable program (shebang) that defines `l:` names is taken for a library: MC8 row 9 is never reported (landed by f823212: `error[library-name-in-program]`) | all | none: the layout check's own test was removed |

## Details

### A terminal pane a page can take

The run a page needs has landed and every game page uses it:
`xetal_play::Interactive` (`start`, `step`, `feed`) stops where the
program reads a line, a key or an event and goes on when the page
feeds it one. What a page still writes for itself is the pane: here
`shared/microscope/src/terminal.rs` (`Live`: the store, the transcript
of lines and pictures) and the `Terminal` component in
`shared/microscope/src/page.rs` (a scrolling list of lines and a text
input).

X_eTaL has its own pane, in its live demo: the output pane of
`xetal-web`, with `xetal-webtui` for the shell and the cell grid of
`xetal-screen`. It is built into that application, so the games
cannot take it, and a second pane written here would drift from it
(what a color looks like, how a key is named, where the cursor sits).

The ask: that pane as a crate of its own, used by the live demo and by
pages like these. For the games it would need:

- a Yew component given a program's text, its libraries and data files
  (name and text, as `xetal-store` holds them) and a seed, with a way
  to start it again (New game, Restart);
- the program's output on the cell grid, so `[]A_T`, `[]C_LS` and the
  colors work in the browser as at the command line;
- typed lines for `[]R_EAD`, single keys for `[]K_EY`, and clicks, keys
  and ticks as `[]E_VENT` lines, each fed where the program waits;
- the pictures a program shows (`[]S_HOW`) in place, and a click on one
  reported in the picture's own coordinates;
- the transcript as text for tests (the games' page tests and browser
  test compare it with the command line's goldens).

Until then the games keep their own pane and use no screen control: a
board is printed again each turn. No game is blocked; this would let
2048, falling blocks, sudoku and the dungeon redraw in place and would
retire `Live` and `Terminal` here.

### A functional update (amend)

Games keep their state as arrays and change a few items each turn.
Without an amend, two games wrote the same helper, an update of
several items at once by a table of every position against every
index:

```
l:u_pdate := { s iv ->
  k := (t_ally iv) d_iv 2
  m := (r_ange t_ally s) '= t_able ((2 * r_ange k) - 1) s_elect iv
  v := ((t_ally s) c_at k) r_eshape (2 * r_ange k) s_elect iv
  (s * n_ot '| r_/_2 m) + '+ r_/_2 m * v
}
```

Ask: APL's amend or an "at" operator (`v 3 7 a_t s`: s with items 3
and 7 replaced by v), along an axis too. Already on X_eTaL's wish list
(priority 1, unplanned).

### Local functions

Inside a function, a helper that uses the function's locals cannot be
defined and applied: `n_ear := { t -> ... }` inside a lambda is not a
function binding there, and a plain name (`dig := { p -> ... }`) is a
variable that cannot be applied. Workaround: top-level helpers that
take the values as arguments (`b l:n_ear t`). Ask: local function
bindings in a lambda's body, closing over its parameters.

### Numbers on a `[]G_RID` board

`[]G_RID` draws a character matrix with each character in its cell
and a 0/1 matrix as dark and light cells, which suits boards of marks
(tic-tac-toe, robot chase) and of lights (lights out). A matrix of
other numbers is drawn as colors from the least to the greatest, on a
linear scale and without the numbers:

```
[]S_HOW []G_RID 4 4 r_eshape 0 2 4 8 16 32 64 128 256 512 1024 2048 0 0 2 4
```

shows a 2048 board as almost all one dark color, with no way to read
the tiles. Ask: an option (a variant or a left argument) to draw each
number in its cell, and a choice of scale (logarithmic, or a small
palette indexed by the value). Workaround: numeric boards are printed
as text, and pictures are used only for character and 0/1 boards.

### The `xetal` binary for WebAssembly (WASI): withdrawn

This repo first asked for a `wasm32-wasip1` build of `xetal-cli` so
pages could run the binary; it fails in `crossterm`, which `ratatui`
brings in. X_eTaL declined it (2026-10-02) in favor of a terminal
pane in Rust and Yew over a resumable evaluator (its saga 25, from the
terminal request), and pages keep the engine library, `xetal-play`.

### A program defining `l:` names

X_eTaL decides that a file is a library when it defines `l:` names.
So a program (a file with a `#!/usr/bin/env xetal` shebang, run with
`xetal run`) that defines one is treated as a library, and the error
MC8 row 9 ("a program defines `l:` names") never appears: with an
expression the message is the library's ("a library holds definitions
only"), and with only definitions it runs, printing types, exit 0.

```
$ printf '#!/usr/bin/env xetal\nl:finish := 15\nl:finish + 1\n' > app.xtl
$ xetal run app.xtl
error[expression-in-library]: a library holds definitions only; ...
$ printf '#!/usr/bin/env xetal\nl:finish := 15\n' > app.xtl
$ xetal run app.xtl      # exit 0
l:finish : Int
```

Ask: treat a file starting with a shebang as a program and report row
9 for its `l:` definitions. Workaround: this repo's layout check
(`scripts/games.py check`, in the gate) rejects them.

Asks already filed by X_eTaL-demos
(`../X_eTaL-demos/docs/xetal-asks.md`) that a game also hits are
copied here with the game named, so this list stands on its own.

### A library that does not parse

Found at X_eTaL 512b3ee (v0.1.0). The import names the export as
missing and lists none, hiding the parse error that caused it:

```
$ printf "l:m_sg := { w -> 'x }\n" > L.xtl
$ printf '"x:" u_se< "L"\np_rint! x:m_sg 2\n' > t.xtl
$ xetal t.xtl
error[not-exported]: x:m_sg is not defined by that library; it defines  at 24..30
$ xetal L.xtl
error[bad-quote]: a quote must touch a function name, `{`, `[` or a symbol at ...
```

Wanted: the library's own error, located in the library, named at the
import.

### `f_ormat<` refuses markup

Landed in X_eTaL d5ae66a (2026-11-15, its ask G21), the day it was
filed: the check also reads a string's plain words (a `<` opening a tag
dropped, a `#` not a comment). Kept here as the record.

Found moving to X_eTaL 538537c (2026-11-15); it began with the macro
contracts of 57cff93 (2026-10-17, MC31): a macro that copies its text
must write every name and number of it. `f_ormat<` does write them, but
the check does not see them in two cases, both ordinary in SVG text:

```
$ printf '%s\n' '@ f_ormat< "<rect \"{1}\""' > t.xtl
$ xetal t.xtl
error[unused-argument]: f_ormat< did not use rect of the text on its right; a macro that copies its text writes every name and number of it (## uses: copied)
$ printf '%s\n' '@ f_ormat< "class=\"light\" rx=\"18\" fill=\"{1}\" stroke=\"#000000\" stroke-width=\"4\""' > t.xtl
$ xetal t.xtl
error[unused-argument]: f_ormat< did not use width of the text on its right; a macro that copies its text writes every name and number of it (## uses: copied)
```

Both come out right without the quotes or the color (`@ f_ormat<
"<rect x={1 + 2}/>"` prints `<rect x=3/>`). What we read in
`xetal-contract/src/uses.rs` (`words` and `loose`), offered as a
pointer, not a diagnosis:

- a piece of the expansion that does not lex as X_eTaL (`<rect "`, an
  open quote) is split into runs of name characters, and `<` counts as
  one, so the piece holds `<rect` and the text's `rect` is not found;
- a piece that does lex is read as code, where `#` starts a comment:
  in `" stroke="#000000" stroke-width="4"` everything after the `#`
  is skipped, so `width` is not found.

Wanted: `f_ormat<` (and `p_anic<`, `t_odo<`, which format the same
way) accepting any text outside its `{}`: only what is inside the
braces is X_eTaL. Counted here by running every format text of `lib/`
and `games/` alone, each `{...}` replaced by `{1}`: 43 of 160 refused
at 538537c, none at c58204b.

### Fast paths for idioms the games use

Where the capitals map and the sudoku solver spent their time at
75e6a5c, each an array idiom that a dedicated built-in or fast path
could serve; the games work around each today, so these are requests
in order of how much they would help the games, measured on our data:

| What the games did, and how long it took | The idiom | Requested |
| ---------------------------------------- | --------- | --------- |
| joining 242 texts with `'{ a b -> e_nclose (d_isclose a) c_at d_isclose b } r_/ b`: 1.37 s | raze: APL enlist, J `;`, K `,/` | a join built-in, or the reduce with `c_at` recognized |
| `(r_ange 207360) m_ember? k` with 20000 items: 13 s | membership and index-of by hashing | hashed `m_ember?` and `i_ndexOf` |
| `'{ x -> n_umbers d_isclose x } m_ap list` gives boxes; two `e_ach` passes to get numbers | mix: APL up arrow | a mix built-in |
| `n_umbers` on 3000 lines (30 KB): 5.9 s | quad-VFI, quad-CSV | linear text-to-number parsing |
| `U '+ '* i_nner M`, 27x81 by 81x9: 1.9 ms | plus-dot-times as a matrix-product kernel | a numeric fast path for `'+ '* i_nner` |

