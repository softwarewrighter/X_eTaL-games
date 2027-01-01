# Changes

Every commit, newest first, grouped by day. Times are Pacific
(UTC-07:00), as committed.

Categories: `feat` new capability, `fix` a bug or wrong behavior,
`refactor` structure without behavior change, `test` tests only,
`build` build and tooling, `game` a game or a change to one, `docs`
documentation, `plan` saga planning and reordering, `release`
milestone release, `chore` agentrail bookkeeping (step complete, saga
archive), `vendor` a refresh of the vendored X_eTaL.

## 2026-12-31

- 17:56 `vendor` X_eTaL pinned at b5587e34 (main of 2026-12-31, from d1360677, 6 commits), asked for by the evolving game. A relative data path is now found beside the program, whichever file reads it (its EG5, X_eTaL's step 302); `[]ENV` and include search roots (`XETAL_INCLUDE`) are new. No game needed a change: every golden passes as it was, the games that load TOML among them. The ask on data paths says the new rule, and the capitals README drops its workaround. The pages, their tests, warnings and timings pass; in the browser test only racer misses the clock check (1 s played in 3 s open), where four games did at d1360677, so the check is near its limit here (saga step realtime-clock).

## 2026-12-30

- 21:25 `vendor` X_eTaL pinned at d1360677 (main of 2026-12-30, from c8ed0ab5, 47 commits), which has the fix the evolving game asked for (its EG3, X_eTaL's step 301): a named function made in a function body no longer keeps every argument and local for the rest of the run. Every Cargo.lock follows the clone's crates. No game's X_eTaL needed a change, and its new lint, `mutable-holds-function`, finds nothing in the games or libraries. Stargazer, not run at the last two moves, gets the narrower type its siblings got at bcdd353 (`l:s_tatus : Int -> Int`; golden and type comment). In the asks, the join of boxed texts is noted as landed (`e_nlist`); the games still use `t:j_oin`. The full gate passes but for one browser check: the clock of falling blocks, racer, tower defense and raycaster (asteroids in one run of two) shows 1 s after 3 s open, where 2 is asked. Falling blocks and racer fail it the same way with X_eTaL 0b3b3be (2026-11-17), so this move did not cause it; saga step realtime-clock follows it up.

## 2026-12-19

- 10:51 `vendor` X_eTaL pinned at c8ed0ab5 (main of 2026-12-18, from bcdd353, 261 commits); the Cargo.lock files follow the clone's crates. No game's X_eTaL needed a change: `xetal lint` finds nothing in any game or library, and neither breaking change since bcdd353 (a name bound in a function is its own, step 237; a function name's underline on its first letter, step 233) touches them. Every game's goldens, web tests (native and wasm32) pass. Ask G12 (numbers in data files, `.xtln`) marked landed; capitals and stargazer still read TOML. `test` capitals' and stargazer's every-click checks drop the box-drawing lines with `grep -F` (fixed strings) instead of a bracket expression, which matched single bytes where no UTF-8 locale is set, and dropped the line under test. The selftest sets a status with `sed -i.bak` (GNU and BSD). Stargazer was not run here: its catalog hosts refused this cloud session.

## 2026-12-02

- 19:52 `build` Rust pinned at 1.100.1 in rust-toolchain.toml (with rustfmt, clippy and the wasm32 target; the user, as in X_eTaL), so every machine and agent builds and lints with one version. `just warnings` (scripts/check-warnings.sh) runs the two never-deferred checks, a warning-free `cargo build --all-targets` and `cargo clippy --all-targets --all-features -- -D warnings`, in every Cargo workspace or those named; `just toolchain-bump [VERSION]` (scripts/toolchain-bump.sh) moves the pin after `rustup update` and runs the check. docs/toolchain.md says how; CLAUDE.md points to it. At 1.100.1 clippy found one `useless_format` in shared/microscope/src/page.rs (a literal through `format!`), now the literal; scripts/check-warnings.skip leaves out games/stargazer/web, which needs the sky catalog assets/fetch.sh downloads (the catalog host refused this cloud session). `just warnings` passes; microscope's tests pass.
- 18:12 `docs` CLAUDE.md: no compiler or clippy warnings before any commit or push (the user): fast checks before a commit and slow ones nightly, a test failure may be fixed forward, but `cargo build --all-targets` with no warnings and `cargo clippy --all-targets --all-features -- -D warnings` in every Rust workspace a change touches are never deferred; a warning is fixed, never silenced, and a new Rust release's warnings are fixed first.

## 2026-11-29

- 11:27 `chore` Saga step xetal-bump-bcdd353 added and closed.

- 11:25 `docs` Asks re-read against X_eTaL bcdd353: three landed. `[]T_ABLE`/`[]L_IST` paths beside the program (their QD9; capitals still runs from its directory, harmless), a functional update as `a_mend` (the games still use their `l:u_pdate`), and `[]G_RID` of numbers as `[]N_GRID` with `[]S_CALE` (boards of numbers still printed as text). Moving the games onto them is game work, not done here.

- 11:23 `vendor` X_eTaL moved from 0b3b3be to bcdd353 (2026-11-29, main), 88 commits: a function returning a comparison's number is now typed Int (X_eTaL's T10), so 13 type-listing goldens (25 lines, `(Num b, Truthy b) => ... -> b` now `... -> Int`) are re-blessed and the matching `# ::` type comments in 13 libraries follow; no program output changed. `a_ssert<` now stops on a failed guarantee (MC34): every guarantee holds, so no golden moved. Every Cargo.lock (21 pages, the microscope, the vendor probe) gains the new crates xetal-assemble, xetal-progression, xetal-range and xetal-window. Sample gate green but for the BSD-sed tooling self-test and stargazer's catalog fetch (both environment, also at 0b3b3be); the sudoku page crate tested.

## 2026-11-17

- 19:07 `chore` Saga step xetal-bump-member completed.

- 18:38 `vendor` X_eTaL moved from 8c49bd8 to 0b3b3be (2026-11-17, main), 11 commits: the terminal released (its ask G1 landed; docs/terminal.md), `m_ember?` hashed (G10, d117449), a debug adapter. Every golden, page test and browser test unchanged (full gate). Asks re-read against X_eTaL's ledger and re-timed here: the terminal landed; the pane a page can take is filed (their G23, planned as step 194); `m_ember?` landed (207360 against 20000: 0.06 s, from 13 s); reading numbers partly landed (`n_umbers` quick; `@ i_nclude<` of a 53 KB file still 30 s). No workaround removed: the map's sorted cells and TOML data are how the game is written now and are not slower.

- 12:01 `docs` A new ask for X_eTaL (the user's go): its terminal pane as a crate a page can take (a Yew component over the resumable run, with screen control, keys, events and pictures); the terminal ask's row points to it. No game is blocked by it.

- 11:29 `chore` Saga step terminal-pane completed.

- 11:10 `refactor` The typed games' pages no longer replay: the page's terminal keeps `play.xtl` running on X_eTaL's resumable run (`xetal_play::Interactive`, in the pin since 8c49bd8; wrapped as `microscope::terminal::Live`, which the click and tick games already used), so the program waits where it reads a line and goes on when one is typed, and a line costs only its own work. X_eTaL's agent pointed out that nothing upstream was blocking this. `session` is now a whole session fed line by line through `Live` and then the end of its input as the command line gives it (`Live::end`: a program waiting for an event gets `end`), so every game's `tests/page.rs` checks the resumed run against the command-line goldens (all unchanged); the store has no typed queue any more; a new test feeds a program line by line and past its end. Restart this game and New game start the program again. The page's notes, microscope's README, the capitals and stargazer READMEs (their "each click runs the program again" limits were already out of date), docs/plan.md, docs/bench.md, docs/audit.md and the terminal request say so; the terminal ask is partly landed: what stays asked is a pane a page can take (X_eTaL's is built into its live demo) and screen control in the browser.

## 2026-11-15

- 21:02 `chore` Saga step xetal-bump-nov completed.

- 20:50 `vendor` X_eTaL moved from 4952874 (2026-10-08) to 8c49bd8 (2026-11-15, main; the user asked for 2026-10-30 or newer), 278 commits. What the new X_eTaL asked of the games: a name is bound once, so no source rebinds a name any more and none uses the changing form (`s!`): a value kept for its effect is `_ := p_rint! ...` (prints, pictures, assertions), a chain of updates to the ECS world is one expression or stages with names of their own (`spawned`, `moved`, `aged`), a scripted game's state is named by stage (`start`, `fired`, `later`), repeated steps are a function over the state (the dungeon's `u:w_alk`), asteroids has `h:p_lace` for a position and a velocity set together (lib/Ecs.xtlm's example, lib/test.xtl, all 21 games' sources and three test.sh programs; every game golden unchanged); lib/Ecs.xtlm declares `c_omponents<` a parsing macro (`takes: text text`, `uses: parsed`) for X_eTaL's macro contracts. Two type goldens changed with what X_eTaL now prints: lib/Text's `l:l_ines` (`(Any a, Num b) =>`) and tower defense's `l:d_raw`, whose `md m_od 2` workaround is gone now that inference is the same every run. Asks: `f_ormat<` refusing SVG markup (43 of 160 format texts, found at 538537c) was filed with two repros and landed upstream the same day (d5ae66a), as did `xetal migrate` inside format templates; marked landed after re-checking: local functions, `p_ower` with a Bool count, the half-written library's message, a library that does not parse, a condition inside a tuple, deterministic inference; named dyadic trains dropped (declined upstream). Workarounds for the landed asks removed (the user): 2048's `1 *` before a `p_ower` count, the maze's seen blocks now numbers (its type golden follows), the Known X_eTaL issue sections of the maze's and tower defense's READMEs. docs/style.md has the bound-once rule; READMEs' excerpts follow.

## 2026-10-12

- 14:00 `chore` Saga step more-covers completed.

- 13:40 `feat` Four more covers (the user's art): Space Rocks on Asteroids, Falling Blocks on Falling blocks, Ray Caster on the Raycaster (its ESRB acronym blurred), Horse Race on Horse race; scripts/covers.py lists them.

- 12:11 `chore` Saga step covers completed.

- 12:01 `feat` Covers on the catalog (the user's cover art): `just covers DIR` (scripts/covers.py, Pillow by uv pip) resizes each NAME-cover.jpg to 320 pixels into images/covers/ (dungeon, maze, racer, side-scroller, stargazer, tower defense, capitals, trek adventure, and the Puzzles group), blurring the ESRB logo and acronym (the E / Everyone rating stays, the user's); each game's card shows its screenshot and, beside its title, its cover; the cards are in sections by group (the table of contents' order, its group names now link to them), and the Puzzles section is headed by its cover and its puzzles' names.

- 11:43 `chore` Saga step raycaster completed.

- 11:41 `game` The raycaster (the user queued it after tower defense): Rays.xtl casts a ray for every column of the picture (120), every ray stepped through the grid at once to its nearer next line until all hit a wall (a fixed point); walls as tall as they are near (perpendicular distance), darker on the side struck going down and with distance; walking a step if your square's four corners fit; a mini map; the map, colors and moves in raycaster.toml (test.sh: an empty room); the golden walks out by a shortest path in 20 seconds.

- 10:05 `chore` Saga step toc-retro completed.

- 09:55 `feat` The catalog's groups (the user: Adventures implied text adventures; rename it Retro, groups alphabetical): Adventures is now Retro (Trek adventure, Star Trek, Robot chase, the dungeon, the maze) and the groups are listed alphabetically: Action, Chance and strategy, Puzzles, Quizzes, Retro. Also: tower defense's l:d_raw makes its view field an Int for certain, as X_eTaL infers that function's type two ways from run to run (an ask).

- 09:55 `build` Python only from the repository's uv environment (the user, again: no system Python): `just venv` makes `.venv` with `uv venv --managed-python` (uv's own CPython, not Homebrew's), and every script sources scripts/venv.sh, which puts `.venv/bin` first on the path (or stops with a hint), so scripts run on their own (not through just) never reach the system's python3 either.

- 08:45 `chore` Saga step td-3d completed.

- 08:33 `game` Tower defense in 3D (the user: animated towers and creeps, three.js with Rust/Yew, X_eTaL writing the scene): the X_eTaL program puts a scene in its picture's metadata (a camera matching its isometric map, the tiles, every piece's model, place, heading, clip and time; the grimoire's piece turning in a window of its panel); microscope gains scene.js (three.js from jsDelivr: the .glb models pooled, each posed at the clip time the program gives) and draws it on a canvas behind the picture, hiding the picture's `flat` parts only while every model is drawn (the flat picture stays without WebGL); A11 records the rule; the browser test reports whether the scene was drawn in 3D; the golden is shorter (the page tests run it three times).

## 2026-10-11

- 19:23 `chore` Saga step td-art completed.

- 19:19 `game` Tower defense draws its pieces from X_eTaL-extensions' 3D models (the user: use the extensions' Blender models): assets/fetch.sh pins the twelve .glb and preview pictures (commit 3a14f1e, SHA-256 each) into the git-ignored cache; the pages build copies them next to the page; with td.toml art = "1" the X_eTaL program draws each piece's picture on the board (at one scale, standing on its tile, the upgrade cost over towers, hit points over creeps) and in the grimoire; the ask is marked delivered (no turntable sheets: the coming three.js view turns the models).

- 19:00 `chore` Saga step tower-defense completed.

- 18:01 `game` Tower defense (the user queued it; 3D towers and creeps asked of X_eTaL-extensions): Defense.xtl on lib/Ecs draws an isometric 2.5D board by one linear map (clicks back to tiles by its inverse, clicks on a tower's box count for the tower); the road by a flood; every tower against every creep in one table, every hitting shot against every creep in another (splash, armor, chill); six waves, three towers at three levels, three creeps, all in td.toml; a grimoire of every piece turning with its numbers; speed 1x/2x/4x (the user: run faster); a message line saying what each click did and each tower's upgrade cost over it (the user did not know how to upgrade, or where the costs were); the grimoire also closes by a click outside it, Enter or x (the user could not close it). Fixes found with it (the user: the grimoire button seemed ignored): lib/Svg's p_icture now sizes the SVG in the view's proportions, and the page maps a click through a letterboxed picture (and the browser test clicks the same way). docs/extensions-ask.md: the twelve models wanted (animated .glb for a three.js view of a scene the X_eTaL program writes, PNG sheets as fallback, an optional TOML mesh for a renderer in X_eTaL). `just venv`: the scripts' Python from a uv environment, first on the path (the user: uv only).

- 14:35 `chore` Saga step tetris completed.

- 14:31 `game` Falling blocks (in the style of Tetris; the user queued it with tower defense and a raycaster): Stack.xtl keeps the well as a matrix and a piece as a small square of 0s and 1s; a piece turns by `o_\ r_ev`, fits where every block lands on an empty cell, lands at the first of every row tried at once; full rows by a row-wise and, cleared by keeping the others; a computer player (`l:a_i`, the `h` key) weighs every turn and column; pieces, colors, well, speeds and points in blocks.toml (test.sh adds an eighth piece); the golden places three pieces by keys and 37 by the computer player.

- 09:33 `chore` Saga step maze completed.

- 09:27 `game` The maze (the user: a first-person view of corridors with a mini map): Walls.xtl carves a new maze from each game's seed in one go (sidewinder: runs by a running sum, the way north in each run by a table of every pair), puts the way out at the farthest block by a flood to a fixed point, and draws the view ahead as SVG from lookups at every depth at once (slanted side walls, the faces beyond openings, the wall ahead, the way out in sight), cut off at its edges; `m` shows a mini map of the blocks seen; the golden walks out in 58 steps (a shortest path); test.sh carves a 12 by 5 maze from maze.toml; the browser test now also takes a redrawn picture as the program's answer to a key; an ask for a comparison that is a number in one place and Bool in another.

## 2026-10-10

- 16:48 `chore` Saga step asteroids completed.

- 16:41 `game` Asteroids, entities that come and go: three waves of rocks to break with the arrow keys and the space bar (Rocks.xtl on lib/Ecs: shots spawned when fired and despawned when spent, rocks hit despawned and their halves spawned in the freed slots, all by masks; every shot against every rock as one table; a field that wraps); the field, waves, rocks, ship and gun in asteroids.toml; test.sh clears a one-rock wave for exactly 520 points; the golden is fifteen seconds of an aiming gunner, ending with the score; the page now sends the space bar as `key space` (it was dropped).

- 13:44 `chore` Saga step racer completed.

- 13:40 `game` The racer: three laps against three rivals with the arrow keys (Race.xtl on lib/Ecs: your car and the rivals one kind of entity; steering, the grass, bumping, the points passed, laps and places each a system over every car at once; the grass from every car's distance to every segment of the track as one table; places by comparing every pair); the track, cars and race numbers in racer.toml; a golden won by a one-key-a-tick driving rule; test.sh adds a fifth rival with no code; the browser test's clock check now looks for any change in how you are drawn after up and right keys.

## 2026-10-09

- 23:39 `chore` Saga step scroller completed.

- 19:40 `game` The side-scroller, the first game moved by the clock: run and jump to the flag (Jump.xtl on lib/Ecs: gravity, movement and collision with the ground as systems over every body, you and the walkers alike; stomping walkers, coins, pits; the level and physics in scroller.toml); a winning golden of 198 ticks found by a search run on X_eTaL itself; test.sh drops a walker from the sky and checks it lands; microscope's Live gains a lean mode for ticked games (no tick lines, only the latest picture kept); the browser test checks a ticked game's clock keeps up and keys move you, and now really passes `ended` to the click check (the dungeon's restart check had been skipped); a catalog group "Action".

- 18:03 `chore` Saga step green-logo completed.

- 18:05 `docs` The green X_eTaL logo (the user): X_eTaL's xetal-logo-green.png, resized into images/, in the README and on the catalog and every game page in place of modern-xetal-logo.jpg (removed), about 3 lines tall with its own aspect ratio; the catalog heading now reads "X_eTaL Games" in bright green (a --brand color, light and dark).

- 17:02 `chore` Saga step dungeon-new-games completed.

- 16:35 `game` The dungeon, a new dungeon every game (the user: the same map on every reload, and Play reopened a finished game): three maps in dungeon.toml, one picked from the seed, with you, the way out (now a `goal` entity, as far from you as the map allows) and every monster and item placed at random on the floor; a win or a loss ends the program, and on the page Play or any key after the end starts a new game (a new seed); the golden now wins (30 keys) and the browser test checks a key after the end starts over; stray picture files committed with the dungeon removed (and ignored).

- 15:41 `chore` Saga step catalog-toc completed.

- 15:37 `feat` The catalog's table of contents (the user): at the top left, in view while scrolling (above the cards on a narrow screen), every game by group (puzzles, chance and strategy, adventures, quizzes), alphabetical, each linking to its card; `group` in every game.toml, checked by games.py (the template lists them); the browser test follows every link.

- 13:36 `chore` Saga step dungeon completed.

- 13:33 `game` Dungeon is live, the first game on lib/Ecs: find the way out with the arrow keys or WASD, fight rats and goblins, pick up potions and gold. You, the monsters and the items are rows of one world matrix (laid out by `"h" ec:c_omponents<`); what each is comes from its components, which `dungeon.toml` gives each kind, so a new kind is data (test.sh adds bats and checks they spawn and chase with no code changed); every rule is a system over every entity at once (the monsters' chase all at once, collisions resolved); the state is a tuple. `lib/Ecs.xtlm`: the left side names the namespace (`"u"` in a program, `"h"` or `"l"` in a library). The browser test plays key games by keydown.

- 13:01 `chore` Saga step events completed.

- 12:58 `feat` A game played by clicks also gets its keys and, when it asks, the clock (for the ECS games): the dialog sends `key NAME` (X_eTaL's own names, `xetal_lineedit::key_name`: Up, Down, Left, Right, Enter, a letter; Escape still closes it; the keys a game uses no longer scroll the page), and `Game::ticks` games are fed `tick 0.05` twenty times a second while the dialog is open (straight to the running game: ticks are not kept). A shell test feeds a key, a tick and a click to a running event loop.

- 12:39 `chore` Saga step ecs-lib completed.

- 12:39 `feat` `lib/Ecs.xtl` and `lib/Ecs.xtlm`, an entity-component system as arrays (the user: a function and macro library here, packaging later): a world is a matrix, a row per entity and a column per field (column 1 alive); the macro `@ ec:c_omponents< "pos:2 vel:2 hp"` writes each component's getter, mask, setter and remover and the world's constructor from the list, every column number worked out when the program is compiled; the functions spawn, despawn, count, write any cells at once (`ec:p_ut`, by one-hot tables) and find every pair of points within a distance (`ec:n_ear`). Systems are whole-column expressions over the entities a mask picks (lib/test.xtl moves every entity with a position and a velocity in one line). Doc-tested (17 examples, the macro's too: the gate's doc tests now cover .xtlm), in the cross-reference.

- 11:08 `chore` Saga step tuples completed.

- 11:05 `refactor` Tuples (X_eTaL Saga 39) where values of different meanings were packed into one argument and picked apart by position: `lib/Svg.xtl`'s `w_ords (x, y, size)` and `l_abeled (view, on)` (their types now say so: `(Float, Float, Float) -> a -> Box Char`), capitals' and stargazer's `s_et (k, v)`, stargazer's `o_ne (i, b)`, lights out's `h:s_tep (r, c)`; every output unchanged; docs/style.md says when (many values of one kind stay arrays).

## 2026-10-08

- 21:22 `chore` Saga step system-chars completed.

- 21:19 `vendor` X_eTaL moved to 4952874 (main) for its system values `[]A` (the uppercase alphabet) and `[]D` (the digits), which now replace the digit and alphabet literals (the user): Play's number reader, sudoku's cells and grid, shut the box, minesweeper's codes, tic-tac-toe's and horse race's keys, Star Trek's columns (`8 t_ake []A`); every output unchanged; docs/style.md says so.

- 19:14 `chore` Saga step sudoku-paste completed.

- 18:56 `game` Sudoku takes your own puzzle (the user's item 4): at the prompt, type or paste 81 cells (0 or . empty; anything else left out), checked first and refused with the reason (not 81 cells, a digit twice in a unit, no solution: `s:p_roblem`). The built-in puzzles moved from the library to `puzzles.toml` (the data-file rule), read with `[]L_IST`; `s:c_ells` reads cells from any text (doc-tested).

- 16:26 `chore` Saga step lights-out completed.

- 16:16 `game` Lights out is live: a 5 by 5 board you click, in the map games' dialog; a press toggles a light and its four neighbors; New puzzle (every one solvable) and Hint, a square of a solution from a solver over GF(2) in X_eTaL. `Lamps.xtl`: the 25 by 25 press matrix by two tables of distances, a board of presses as one product mod 2, Gaussian elimination mod 2 (rank 23; the scripted game shows the two quiet patterns behind four solutions per puzzle); test.sh presses every square, both buttons, and solves 50 random puzzles.

- 14:48 `chore` Saga step xetal-doc-site completed.

- 14:42 `vendor` X_eTaL moved to d284a8c (main; the user: the doc tool's new site): `/doc/` regenerated by the tool itself, its sidebar grouped by directory with a heading per game (no fix-up here: fixes belong in the tool); private helpers written `h:` (`xetal migrate`, which left the names inside `f_ormat<` templates bare: fixed by hand, an ask); the `h:` alias is reserved, so horse race imports its rules as `hr:` (the game page reads the alias from play.xtl); types show `Any a =>` (8 library goldens and the type comments rebased, nothing else changed); lib/test.xtl left out of the docs.

- 13:12 `chore` Saga step live-clicks completed.

- 13:09 `fix` Clicks on the map games no longer slow down as a game goes on (the user): the page kept replaying every click from the start; now it keeps the program running between clicks (`microscope::terminal::Live`, on X_eTaL's resumable run, `xetal_play::Interactive`) and feeds each click to the waiting program. The browser test's eight capitals clicks in 722 ms (from 3443), stargazer's six in 324 ms (from 1245), and the same per click however long the game. Both games' page tests check that feeding the golden's clicks one at a time gives the replayed transcript.

- 12:02 `build` The sample gate in 4 seconds (from 51, and 600 on a loaded machine): every job and every test-games.sh run called build-xetal.sh, which ran cargo, so the parallel jobs queued on cargo's lock; the gate now builds X_eTaL once and exports XETAL_BIN, which build-xetal.sh returns as it is.

- 11:43 `chore` Saga step assert-macros completed.

- 11:05 `test` Every scripted game states what it guarantees with X_eTaL's system macro `a_ssert<` (23 assertions, the conditions as written: a winner, every secret found within 7 guesses, perfect play a draw, every move for a 7 adds up to 7, a slide keeps the tiles' total, the sudoku keeps every given, a capital's nearest city is itself, a star among its own choices, ...), bound so the goldens are unchanged; a failing one writes to standard error and fails the tests (the tooling self-test proves both ways). docs/style.md says when.

- 07:56 `chore` Saga step docs-xref completed.

- 07:41 `docs` The cross-reference on the live site (the user asked for it, with ## and ### comments shown): every library's and program's comments in X_eTaL's convention (## documentation, ### sections, # notes; 41 files converted, 85 exports documented that had no description of their own); ## >> examples for every export of the shared libraries (46, run by `xetal doc --test` in the gate); `scripts/check-docs.py` (every export has a ## block, in the gate); `scripts/build-docs.sh` writes `xetal doc --out` into `pages/doc/` with the site; the catalog's Start here and every game page link to it (the browser test follows each link); docs/style.md says how.

## 2026-10-07

- 20:33 `chore` Saga step gate-sizes completed.

- 20:19 `fix` The browser test took about 33 s per page doing nothing: closing a tab asked Chrome's /json/close for JSON, and it answers with text, so the request was retried a hundred times. A plain request now: the whole browser test in 18 s (from 367 s), the affected gate over every page in 3 minutes (from 9.5). A game played by clicks says an error at the top of its dialog ("The program stopped: ...") rather than leaving a picture that seems frozen. `--affected` times natively only the games whose X_eTaL changed (`affected.py --timed`; `bench.py --native`), and plays the touched pages once.

- 17:52 `build` The gate in three sizes (the user: 25 minutes is not acceptable; after X_eTaL's D108): `just gate` is the sample, every check and every game's goldens in parallel, each to its own log under work/gate/ (51 s from about 25 minutes); `--affected` adds the page crates, pages, browser test and timings of the games the change touches (`scripts/affected.py`, with a self-test: a game's files, the shared libraries its page carries, or everything for the shell and the page scripts); `--full` is everything. `scripts/check-busy.sh` refuses to start on a busy machine (another cargo, gate or trunk serve here). `build-pages.sh`, `bench.py` (rows too) and `test-games.sh` (`TEST_GAMES_WEB=0`) take the touched games.

- 17:52 `fix` Stargazer froze after choosing the north sky (the user): a round took a bright star from a band that part of the sky does not have, an error every later click replayed; a band now gives what it has and the round fills from the rest. Capitals: two overlapping Caribbean dots, and a click always opened the first; both games open the nearest marker. Both games' test.sh now clicks every button from every view and every answer of every marker in every round.

- 17:26 `chore` Saga step stargazer completed.

- 17:09 `game` Stargazer is live, modeled on the capitals map (the user's design): Play opens a sky you click; five named stars ringed, mixed one bright, two middling, two faint; a star's menu offers it and one star from each brightness band, from anywhere in the sky (not the nearest stars: too hard); verdicts, labels, score and the parts of the sky (seasonal evening skies, the poles) on the picture. `Sky.xtl` writes the SVG with `lib/Svg.xtl`; the data is TOML: the Yale Bright Star Catalog (NASA, public domain) and the IAU Catalog of Star Names (CC BY) fetched by `assets/fetch.sh` into the untracked `sky.toml`, and the tracked `stars.toml` (parts of the sky, bands, mix, your own stars; `test.sh` adds one). The browser test also checks that a game played by clicks has only its Play button.

- 15:23 `refactor` A game played by clicks has only its Play button (the user: New game and Restart did nothing visible there; its rounds start on the map); `lib/Svg.xtl`, the pictures-and-clicks pieces of the capitals map (numbers in texts, whole numbers, rectangles and labels, hit tests, the button row and the menu laid out and drawn, the whole picture) for every game played on a map, tested in `lib/test.xtl`; `Atlas.xtl` uses it, its pictures byte for byte the same.

- 14:20 `chore` Saga step capitals-map completed.

- 13:58 `game` Capitals rebuilt as a map you click (the user: the first version was broken and unusable): Play opens a large dialog (Escape, its X or a click outside close it; `#play` opens it at once) with X_eTaL's picture: Natural Earth's 1:50m country outlines, unlabeled, so each red dot lies in its country; click a dot, then its name among four nearby cities (1:50m populated places, nearest by every distance at once); dots turn green or orange and are named; the score and region buttons (zoomed views) are on the map. `Atlas.xtl` writes the whole SVG (`f_ormat<`, `t:j_oin`) and tests the clicks; `play.xtl` is an event loop on `[]E_VENT`. The shell: `Game::interactive` (the dialog; clicks become `click X Y` lines in the picture's coordinates, replayed like typed lines), data files shown as data; the browser test clicks the map and closes the dialog all three ways. `lib/Text.xtl`: `l:j_oin` (pairs, level by level: 90 ms where a reduce took 1.37 s). docs/plan.md A11 revised for clicks; a request: fast paths for idioms the games lean on (raze, hashed membership, mix, parsing, matrix product), with our timings and workarounds.

- 12:28 `chore` Saga step capitals completed.

- 11:45 `game` Capitals is live: name the capital at the dot from four choices (it and its three nearest in the region); a region and a count chosen at the start; score, and how far a wrong choice is. `Atlas.xtl` reads its data from TOML (`[]T_ABLE`, `[]L_IST`): Natural Earth's coastlines and 199 capitals (`assets/fetch.sh` and `convert.py` write the untracked `assets/cache/world.toml`) and `places.toml` (tracked: the regions and places of your own; `test.sh` adds two and checks them); 21615 points projected at once, the map drawn by `[]G_RID`, every distance at once. The shell stores data files by their paths (a test). Asks filed: data paths relative to the working directory, a clearer half-written-library message.

- 10:23 `build` The Cargo.lock files follow X_eTaL 75e6a5c (its TOML reader crates), left out of the move's commit.

- 10:22 `chore` Saga step xetal-tables completed.

- 10:22 `vendor` X_eTaL moved past v0.1.0 to 75e6a5c (main, untagged; the user's decision) for TOML data files (`[]L_IST`, `[]T_ABLE`): every golden, type and browser check unchanged; tic-tac-toe faster (45 to 28 ms); asks filed from the capitals work: text-to-number parsing and `i_nclude<` slow on long text, `m_ember?` slow on long vectors, numbers in data files (X_eTaL's `.xtln`), and Star Trek 2.7 times slower since f823212 (already so at v0.1.0).

## 2026-10-05

- 19:04 `chore` Saga step sudoku-play completed.

- 19:04 `game` Sudoku is live: `play.xtl` at the terminal (choose a puzzle; row column digit, refused with the reason when the cell is a given or a peer holds the digit; h a hint, c a cell's candidates, s the solution, q to stop), its golden from `expected/play.in`; the page (terminal and notebook, tests matching the CLI goldens natively and in headless Chrome); the scripted game checks status and hint; screenshot; README, catalog, idiom table; its times added to the bench baseline. Capitals and stargazer inserted as the next steps (12, 13).

- 17:36 `chore` Saga step sudoku-solver completed.

- 17:36 `game` Sudoku, the solver: `games/sudoku/` with the rules library `SudokuGrid.xtl` (an 81 by 9 candidate array; every unit's digit counts at once by selecting with a 27 by 9 table of cells; naked and hidden singles at once; rounds to a fixed point; search on the cell with the fewest candidates) and `sudoku.xtl`, four puzzles from Wikipedia's to Arto Inkala's (solved in 0.8 s); goldens and type comments; in the catalog as in progress; asks filed: `i_nner`'s cost (the table selection is 20 times faster).

- 15:05 `plan` New games no longer wait for the launch (the user: "launch is delayed, do not delay games"): sudoku-solver and sudoku-play inserted as steps 10 and 11, before assert-macros and the terminal pane; CLAUDE.md rule 6 and the plan's priorities revised.

- 14:28 `chore` Saga step format-macros completed.

- 14:25 `refactor` Messages written with X_eTaL's system macro `f_ormat<` (`@ f_ormat< "SCORE {t:s_core s}"`, the template checked when the program is compiled) instead of `c_at`/`f_ormat` chains: 39 lines in the terminal games, the scripted guess and Star Trek's library; every golden unchanged; docs/style.md says when; an ask filed: a library that fails to parse is reported as missing its exports.

- 14:10 `plan` The macros saga (plan saga 6) starts while the terminal pane waits on X_eTaL's release: format-macros and assert-macros inserted as launch steps 9 and 10.

- 10:05 `vendor` X_eTaL pinned at its v0.1.0 (512b3ee); every output, type and timing check unchanged.

- 09:42 `fix` The browser test opens each tab blank and navigates it explicitly (an evaluation caught in a tab's first navigation could go unanswered and hang the run), gives every DevTools call a time limit, closes each tab when done, and checks the catalog first.

- 01:45 `test` `just verify-live`: the browser test against the deployed site (scripts/browser-test.mjs --url); v0.1.0's site verified live: all nine games, their notebooks, pictures, title links and dialogs, and the catalog.

- 01:15 `chore` Saga step audit-tag completed.

- 01:05 `release` v0.1.0: nine games live, written in idiomatic X_eTaL on shared libraries, X_eTaL pinned at f823212; docs/audit.md records the state at the tag (games, the gate, timings, asks, the linked repositories, the saga record, known limits); every outside link checked; the audit's unclaimed work commits recorded in a retroactive step.

- 00:42 `chore` History rewritten (the user's decision, before the launch): every past commit's pages/ and vendor/ purged with git filter-repo (95 commits to 92; the three that only touched them dropped), commit hashes in messages and in the saga records mapped to the new ones; force-pushed.

- 00:28 `chore` Saga step clone-and-publish completed.

- 00:08 `build` X_eTaL is no longer vendored: XETAL_COMMIT (one tracked line) and scripts/xetal.sh clone it into work/xetal and link bin/xetal (X_eTaL's docs/vendoring.md); just xetal-bump moves it; vendor/xetal (3.3 MB of X_eTaL's source) removed. The site is no longer tracked: the gate builds pages/, just publish makes it the only commit of the gh-pages branch, and GitHub Pages serves that branch (the upload workflow removed).

## 2026-10-04

- 23:23 `chore` Saga step american-spelling completed.

- 22:15 `fix` American spellings only: scripts/check-spelling.py (with its self-test) in the gate; 60 British forms fixed in docs, comments, game text and identifiers (the page shell's module renamed to color); CLAUDE.md says so.

- 21:50 `chore` Saga step promotion-blockers completed.

- 21:28 `vendor` X_eTaL f823212 vendored: macros, typed screen control, d_ecode on any numbers, and the fix for this repo's program-with-l: ask; every output unchanged; the games 1.6 to 4 times faster (robot chase 43 to 14 ms); a new timing baseline; asks updated.

- 16:24 `chore` Saga step start-here completed.

- 16:22 `docs` The catalog opens with Start here: what you are looking at, why an array language (three lines from the games drawn by X_eTaL's renderer), how to try one, and the X_eTaL family's sites; the README lists the whole family.

- 15:38 `chore` Saga step bench completed.

- 15:33 `test` `just bench` (in the gate): every game's scripted, terminal and page times against a committed baseline, failing above 15 % slower; docs/bench.md, with the games timed before and after X_eTaL's table/inner-product slowdown (robot chase 1.7 times slower) for X_eTaL saga 30.

- 15:06 `fix` The browser test waits for each page to load and retries an evaluation lost to a page reload (an intermittent failure in the gate run of the port change, which was committed despite it; the gate passes on the same content).

- 14:58 `build` This repository's local port is 8473 (`just serve`, `just serve-pages`), unique among the X_eTaL repositories so a demo from each can run at once; automated tests keep picking free ports.

- 14:52 `fix` The browser test and the screenshots pick free ports: a fixed port collided with a sibling repository's server, so the gate failed against the wrong site (and the about step was pushed on that failed run; its content is verified by this run).

- 13:56 `chore` Saga step about completed.

- 13:52 `feat` Game titles, on each page and in the catalog, link to the game's Wikipedia article (a page glyph, a new tab) or open a dialog on its history and play (closed by Escape, a click outside, or its X); wikipedia or about in game.toml; tested in headless Chrome.

- 11:46 `chore` Saga idioms archived; saga launch started (about, bench, start-here, terminal-pane, promotion-blockers, audit-tag).

- 11:42 `chore` Saga step idioms-release completed.

- 11:41 `release` Idioms: all nine games in idiomatic X_eTaL on lib/ with outputs unchanged; the "one array idea per game" table in the README and the catalog (from each game's lesson); the style guide's idioms; asks for named dyadic trains and Bool power counts; saga 4's retrospective.

- 09:46 `chore` Saga step 2048-idioms completed.

- 09:45 `refactor` 2048 in idiomatic X_eTaL: the move left as a train of atops, turning the board as transpose and reverse to a power of 0 or 1, the status as the first condition, Play; outputs unchanged; 101/633 to 89/641.

## 2026-10-03

- 21:47 `chore` Saga step minesweeper-idioms completed.

- 21:45 `refactor` Minesweeper in idiomatic X_eTaL: neighbor counts, squares and spacing from Board, input by Play; outputs unchanged; 94/774 to 88/688.
- 21:45 `feat` lib/Play: l:l_ine (the line typed) and l:n_umbersIn (the numbers in a line); l:n_umbers and l:l_etter built on them.

- 19:54 `chore` Saga step shut-the-box-idioms completed.

- 19:52 `refactor` Shut the box in idiomatic X_eTaL: the moves as a mapped strand printed by Text, the score as an inner product, the status as the first condition, Board and Play; outputs unchanged; 77/498 to 64/473.

- 19:14 `chore` Saga step tic-tac-toe-idioms completed.

- 19:12 `refactor` Tic-tac-toe in idiomatic X_eTaL: the quick player's rating as one inner product (four features, four weights), minimax as negamax, the status as the first condition that holds, one code board for text and picture, Board and Play; outputs unchanged; 92/667 to 85/632.

- 18:36 `chore` Saga step trek-idioms completed.

- 18:28 `refactor` Star Trek in idiomatic X_eTaL: Board, State, Text and Play from lib/, the state's positions named; outputs unchanged; 330/2542 to 317/2402.
- 17:15 `chore` Saga step trek-adventure-idioms completed.

- 17:14 `refactor` Trek adventure in idiomatic X_eTaL: the text table read by Text, updates by State, named state positions, every action's refusals as data (failed checks pick the message), Play; outputs unchanged.

- 15:55 `chore` Saga step robot-chase-idioms completed.

- 15:54 `refactor` Robot chase in idiomatic X_eTaL: Board for squares and spacing, the sign as a fork, robots per square as one inner product, one code board for text and picture, Play; outputs unchanged; 167/1410 to 149/1192 lines/tokens.
- 15:54 `fix` lib/Board's l:r_c gives rows over columns (a 2-row matrix), as documented.

- 14:57 `chore` Saga step guess-idioms completed.

- 14:55 `refactor` Guess the number in idiomatic X_eTaL: the answer as a dyadic fork `t [< - >] g`, the range update by a max and a min, Play for input, type comments; outputs unchanged.

- 13:59 `plan` Reprioritized after the ecosystem review (X_eTaL docs/research4.txt): no new games before the launch; idioms first (ending with an idiom -> game table), then a launch saga (X_eTaL's terminal pane in every page, promotion-blocker checks, a performance baseline and regression check, Start Here, an audit and a tag), then macros; enums/tuples/records/signatures/errors/extensions and new games after the launch. Lights out moves to the post-launch games.

- 13:58 `chore` Saga step horse-race-idioms completed.

- 13:56 `refactor` Horse race in idiomatic X_eTaL: the leaders and winners as trains, a simpler track table, Play for input, type comments on every export; outputs unchanged.
- 13:56 `test` scripts/check-types.py (in the gate): a library's type comments must cover every export and equal the inferred types.

- 13:34 `chore` Saga step shared-libraries completed.

- 13:31 `feat` Shared X_eTaL libraries in lib/ (Play, Text, Board, State) with their own tests in the gate; XETAL_PATH set by the scripts; game pages can load and show shared libraries.

- 12:44 `chore` Saga step metrics-style completed.

- 12:44 `docs` docs/style.md, the house style for the games' X_eTaL (arrays first, trains, shared libraries, type comments, right-to-left traps, what waits on X_eTaL); `just size` measures each game (lines and tokens); the sizes before the idioms saga are in the plan.

- 12:40 `chore` Saga grids archived; saga idioms started (13 steps).

- 12:02 `chore` Saga step gallery-2-release completed.

- 12:01 `release` Gallery 2: nine games live; saga 3 closed early (lights out moves into saga 4, the terminal pane into saga 5); its retrospective.

- 11:50 `plan` Two refactoring sagas after the user's review ("ported" code, a narrow subset of the language): saga 4 rewrites every game in idiomatic X_eTaL with what exists now (metrics and a style guide, shared libraries Play/Board/Text/State, trains, tables over branches), saga 5 adopts X_eTaL's coming features as they land (terminal pane and screen control, macros, enums/tuples/records, signatures, errors, extensions). Asks filed: amend, local functions.

- 10:09 `chore` Saga step 2048 completed.

- 10:07 `game` 2048, live: every row slid and merged at once (running counts, a table, places in runs by a max-scan), the moves by turning the board; the shared page.
- 10:07 `fix` Status tests written `f s = 1 ?` read `f (s = 1)`: corrected in minesweeper and robot chase (right before only by coincidence; outputs unchanged).

- 09:55 `chore` Saga step minesweeper completed.

- 09:52 `game` Minesweeper, live: every square's count at once by rotations (as Life), opening by a flood fill grown to a fixed point, the field also as a picture X_eTaL draws; the shared page.

- 09:05 `chore` Saga step x-pictures completed.

- 09:04 `feat` Boards as pictures X_eTaL draws: tic-tac-toe and robot chase show `[]S_HOW []G_RID` of their boards each turn (the page scales them up; the runner ignores the CLI's "drawn PATH" lines); tests check they appear; ask filed for numbers in `[]G_RID` cells and a color scale.

- 08:55 `chore` Saga step shut-the-box completed.

- 08:51 `game` Shut the box, live: every subset of the tiles at once (a 9 by 512 bit matrix, all sums by one inner product, the moves by one mask); the terminal game lists the moves; the shared page.

- 08:32 `chore` Saga step tic-tac-toe completed.

- 08:29 `game` Tic-tac-toe, live: the lines as a table of square numbers (every line's sum by one selection and one reduce), a quick player rating every square at once, minimax by recursion; you are X at the terminal; the shared page.

- 07:51 `chore` Saga step vendor-refresh completed.

- 07:50 `vendor` X_eTaL 70e129d vendored (transpose `o_\`, the resumable run of X_eTaL saga 25, kernels for higher-order built-ins); every golden, page test and browser test passes unchanged; pages rebuilt on it.

- 07:16 `chore` Saga basic archived (terminal-pane carried over); saga grids started.

- 07:14 `chore` Saga step terminal-shell completed.

- 07:14 `plan` Step terminal-shell closed: its work (the text games' shared page) was done by accurate-pages; only terminal-pane, waiting on X_eTaL, remains in saga 2.

- 07:11 `chore` Saga step gallery-1-release completed.

- 07:07 `release` Gallery 1: the horse race and the four COR24 BASIC games live; the catalog's intro and summaries describe the accurate pages; every card has its screenshot; saga 2's retrospective; saga 3's plan revised for boards drawn by X_eTaL.

- 06:24 `chore` Saga step trek completed.

- 06:15 `game` Star Trek, live: the galaxy as three 8 by 8 planes made at once, a quadrant entered by a random order and its inverse, courses and torpedo tracks as whole paths, phasers as one masked subtraction, the long-range scan as a window cut by one selection; terminal game, scripted game, the shared page; a destroyed Klingon leaves the galaxy too.

## 2026-10-02

- 19:55 `chore` Saga step trek-adventure completed.

- 19:53 `game` Trek adventure, live: "Star Trek: Decaying Orbit" as tables (157 lines of text with a key and a condition each, a room picked by one mask, exits a 9 by 9 table, the state one vector changed by a table-driven update); terminal game with a full winning session as its golden; the walkthrough played into a table of states; the shared page.

- 19:19 `docs` Ports are one-time rewrites: the links to and quotes of the BASIC originals are gone from the game READMEs.

- 19:17 `docs` The BASIC originals are no longer copied into games/*/original/: each README links the .bas file in web-sw-cor24-basic, pinned to the commit ported from.

- 19:02 `chore` Saga step robot-chase completed.

- 18:57 `game` Robot chase, live: the COR24 BASIC game with every robot moving at once (a 2 by 12 matrix plus the sign of the difference), crashes by a table of every robot against every other, the scan by summing a 4 by 4 by 4 by 4 array; terminal game, scripted game with a made-up crash, the shared page; tested natively and in headless Chrome.
- 18:57 `fix` Empty printed lines keep their height in the page's terminal and notebook.

- 17:32 `chore` Saga step accurate-pages completed.

- 17:31 `fix` Pages show only what X_eTaL prints or draws: one shared game page (the game's play.xtl in a terminal, its scripted program as a notebook, the sources); the Rust-drawn tracks, highlights, chips and candidate grid are gone. The horse race's own view now marks the winners.
- 17:31 `test` `just browser-test`: headless Chrome types each game's play.in into its built page and requires the terminal and notebook to match the goldens; in the gate.
- 17:31 `plan` No WASI build of `xetal` (X_eTaL's decision): the request is updated, the asks entry is filed as X_eTaL's saga 25 (a resumable evaluator and a Rust/Yew terminal pane), and the step waiting on it is terminal-pane.

- 15:23 `docs` A request to X_eTaL for a terminal: a `[]TE` interface, a sw-tos-style browser terminal replacing `window.prompt` for input, and a cargo feature so the `xetal` binary builds for wasm32-wasip1 (docs/xetal-terminal-request.md).

- 15:06 `docs` Ask filed: the `xetal` CLI cannot be built for wasm32-wasip1 (ratatui/crossterm via the editor and line editor); pages keep the engine library until a feature lets the real binary run in the browser.
- 15:06 `build` `just repl SLUG`: the X_eTaL REPL in a game's directory, its rules library importable.

- 15:02 `fix` The logo replaced by the corrected one ("eXperimental Extensible Typed Array Language"), in images/ and the published pages.

- 13:57 `chore` Saga step guess completed.

- 13:55 `game` Guess the number, live: NumberGuess.xtl (the answer rule item by item; the secrets still possible, every candidate against every guess by one table; the halving player winning all 100 games at once), play.xtl as the COR24 BASIC game plays (tested with typed guesses), the page running play.xtl unmodified in a terminal beside the hundred candidates.
- 13:55 `feat` Page shell: `terminal::session` runs a terminal program with everything typed as its keyboard and returns the transcript, typed lines echoed where they are read.
- 13:55 `fix` Pages show the program they run (with its `u_se<`) and the library separately, so `l:` names appear only in the library; stage chips quote the program's calls.
- 13:55 `test` The layout check rejects a program defining `l:` names, a library without exports, and a library named like its game (they collide on a case-insensitive disk); self-tested; ask filed for X_eTaL's own check.

- 12:32 `chore` Saga foundation archived; saga basic (the COR24 BASIC games) started.

- 12:30 `chore` Saga step horse-race completed; saga foundation done.

- 12:29 `game` Horse race, live: the rules as a library (HorseRace.xtl: a round is `p + r_oll! 5 r_eshape 3`, the winners `w_here p = 'm_ax r_/ p`, the track a character matrix), a scripted race, a terminal betting game (tested with typed moves), and the page (the track X_eTaL draws, each round's rolls, the stages highlighted in the rules); README beside the APL original.
- 12:29 `feat` Page shell: `library` puts a game's rules library in the engine's in-memory store so pages `u_se<` it; `output_seeded` gives each turn new rolls.
- 12:29 `build` A green favicon (the X_eTaL-demos icon, recoloured).
- 12:29 `docs` The expansion is "eXperimental Extensible Typed Array Language" (one capital X).
- 12:29 `plan` Rules as one library per game (A4 revised); the COR24 BASIC games (guess, robot chase, trek adventure, trek) are saga 2, before the grid games.

- 09:06 `chore` Saga step pages-pipeline completed.

- 09:04 `build` Live site: shared/microscope (the page shell, copied from X_eTaL-demos) tested in the gate; the catalog (pages/index.html, cards with each game's lesson) from game.toml; `just pages`, `serve-pages`, `serve`, `screenshots`; the upload-only Pages workflow.

- 08:53 `chore` Saga step game-layout completed.

- 08:53 `build` Game layout: games/_template (game.toml, README, the protocol skeleton), scripts/games.py, scripts/test-games.sh (goldens with expected/NAME.in as standard input, web/ tests, test.sh), its self-test in the gate, new-game, run-game, fetch-assets; recipes games, new-game, run, play, show, test, test-game, bless, fetch.

- 07:16 `chore` Saga step vendor-xetal completed.

- 07:09 `build` Vendoring: `just vendor [REF]` snapshots a committed ref of ../X_eTaL into vendor/xetal/ (VENDORED records it); `just xetal`, `xetal-version`, `eval`, `check-vendor`; tools/vendor-probe proves xetal-play works natively and for wasm32; the CLI reports the vendored commit; all in the gate.
- 07:09 `vendor` X_eTaL 39938f3 vendored.

- 06:57 `chore` Saga step scaffold completed.

- 06:57 `plan` Scaffold: the agentrail process (saga foundation), CLAUDE.md/AGENTS.md, README, COPYRIGHT, LICENSE, CHANGES.md, justfile, the gate, docs/plan.md (architecture, the gallery of 20 games, four sagas), docs/xetal-asks.md.

- 06:01 `chore` First commit: an empty README.
