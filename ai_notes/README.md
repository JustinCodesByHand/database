# AI context dump — MiniDB

**Snapshot:** 2026-11-30 · branch `main` · HEAD `0854e76` · clean working tree
**Build:** `make test` → **54 tests, 0 failed**, ASan/UBSan clean
**Purpose:** a single-file resume point for a new AI session. The repo's permanent knowledge map is
`ainotes.md` → `notes/`; this file is a dated snapshot, not a replacement.

> **Read order for a new session:** `AGENTS.md` (always loaded, teaching doctrine) → this file →
> `notes/44-parser-ast.md` (current chapter) → `todo` (short queue) → `notes/90-log.md` only when
> the *why* matters. Trust the repo over any note when they disagree.

---

## 1. What this project is

MiniDB is a C database built from the guide at `src/minidb-c-guide.md`. Two jobs, never in
conflict:

1. Finish MiniDB in chapter order.
2. Install **understanding** in the learner's brain — not recitation. A topic is done when it
   feels obviously true, not when it can be repeated.

The teaching harness is `AGENTS.md`, adapted from LearnHarness (AGPL-3.0). Its method:
measure the edge → plan the minimal tree → teach one reasoning step at a time → check by
application → practice later from an inactive state. Voice is dry: no praise, no softening,
no performed profundity. One question per turn.

The learner has repeatedly said "just write it" / "just finish it" for mechanical work. **Honor
delivery immediately, then teach what was written and check it landed.** Do not gate delivery
behind a quiz. Do not supply full implementations when he is working a step himself.

---

## 2. Build, run, test

```sh
cd /home/jcmac/code/database

make build/tests                 # compile only
timeout 120 make test            # build + run (timeout: hangs are a real failure mode)
timeout 30 script -qec ./build/tests /dev/null   # assert abort discards piped stdout
make all                         # build ./build/minidb
make scratch ARG="\"'hello'\""               # tokenizer scratch; quote carefully
make fmt                         # clang-format -i over src + tests
```

Strict flags, all `-Werror`:

```text
-std=c17 -Wall -Wextra -Werror -Wshadow -Wconversion -Wpointer-arith
-g3 -O0 -fsanitize=address,undefined -fno-omit-frame-pointer
```

The Makefile globs `src/**/*.c` and `tests/*.c`, so new files are picked up automatically.
`tests/scratch.c` is excluded from `build/tests` because it has its own `main()`.

**Scratch quoting gotcha:** to tokenize `'hello'`, use
`make scratch ARG="\"'hello'\""`; `ARG="'hello'"` loses the apostrophes to the shell.

**Commit/push:** commit small; the post-commit hook auto-pushes `main`. Verify file state on disk
before building after edits — editor clobbering has happened here.

---

## 3. Current learner edge (measured, not guessed)

Solid:

- Token as a span: `token_string == input_string + source_index`, `token_length` in bytes.
- Cursor exit invariant: after scanning, the cursor is on the closing quote (string) or NUL
  (EOF). Length is computed before consuming the closing quote.
- `error_pos` is an offset; `source_index = starting_offset_position + 1` is an offset, not a
  pointer and not the byte value.
- `match` vs `expect` at the token level: match consumes only if present; expect consumes or
  errors.
- `had_error` is the list-level error signal; `token_type == token_error` is the lexical signal
  inside a scanner. Only `had_error` survives an allocation failure.

Fragile / recently corrected:

- `-Wswitch` and `default:`: a `default:` **suppresses** the missing-enumerator warning. He first
  answered that adding `TOKEN_BOOL` would still fail the build with `default:` present — wrong.
  Correct model now recorded in `notes/42`.
- EOF token points at the NUL (end of input), not the last visible byte. He initially answered
  "the closing quote" twice. Corrected with explicit indices.
- He tends to name the on-disk state when asked about a hypothetical. Questions must say which
  value "unchanged" refers to.

**Pending check (unanswered):** a parse error fires halfway through building a `WHERE`
expression after several `Expr` nodes were allocated — *why is there nothing to free?* The
expected answer is the arena/lifetime chain: all nodes are one block, `arena_free` releases them
together, and the caller frees the arena even on error.

---

## 4. Chapter 2 — tokenizer: complete

**48 tokenizer + repl tests were green before the Chapter 3 skeleton added 6 more; total is 54.**
Chapter 2 parts 1-10 are done and committed.

### Contract

```c
typedef enum { TOKEN_SELECT, ..., TOKEN_EOF, token_error } tokentype;

typedef struct {
  tokentype token_type;
  const char *token_string;   /* view into source; NOT NUL-terminated at span end */
  size_t token_length;        /* bytes in the span */
  size_t source_index;        /* offset of first byte in the whole source */
} Token;

typedef struct {
  Token *token_list_buffer;
  size_t total_num_tkns;
  size_t tknlst_capacity;
  bool had_error;
  const char *error_msg;
  size_t error_pos;
} TokenList;

TokenList *tokenize(const char *input_string);
void token_list_free(TokenList *);        /* NULL-safe */
const char *token_type_name(tokentype);   /* enum spellings, "UNKNOWN" fallback */
```

### Invariants

- Every token is a `(pointer, length)` span; no copies, no NUL at the end.
- `token_string == input_string + source_index` for every token, including EOF.
- EOF is a zero-length span at the NUL: `{TOKEN_EOF, input + cursor, 0, cursor}`.
- On a lexical error: return the **partial** list, `had_error = true`, `error_pos` at the bad
  byte, one stderr line at detection, **no EOF token**, stop scanning.
- On allocation failure: same list-level contract, `error_msg = "out of memory"`, `error_pos` at
  the token being pushed. OOM is reasoned about, not deterministically tested.
- `grow_list_capisity` returns `bool`; `realloc` uses the temp-pointer pattern; capacity doubles
  from 0 → 1.
- `token_type_name` handles all 27 enum values with **no `default:`** (so `-Wswitch` catches a
  new enumerator), fallback `"UNKNOWN"` after the switch.

### Scanner facts

- 11 keywords, case-insensitive, prefix-safe (`selection` is IDENT, not SELECT).
- Punctuation/operators: `, ; ( )`, then `= != < <= > >=`; two-character lookahead for the last
  three. `*` is `TOKEN_STAR`.
- Identifiers: `isalpha || '_'` first, then `isalnum || '_'`; casts to `(unsigned char)` before
  `<ctype.h>`.
- Numbers: digits only; `TOKEN_NUMBER`.
- Strings: single quotes only, no escapes; quotes excluded from the span; interior whitespace
  kept; `''` is a valid zero-length string; unterminated reports the **opening quote** position.
- Unknown bytes (`@`, a lone `!`, …) call `error_reporting` and truncate the list.

### String dispatch guard (final form, 2026-11-27)

```c
Token string_token = tokenize_string(&lexer, starting_offset_position);
/* tokenize_string sets had_error on an unterminated string; pushing that
 * failed token would let tkn_list_add overwrite error_pos/error_msg. */
if (!lexer.lex_tkn_list_struct->had_error) {
  tkn_list_add(lexer.lex_tkn_list_struct, string_token);
}
```

Earlier this guard checked `token_type == token_error`; it now uses the contract-level
`had_error`. `'abc` → empty list, `had_error = true`, `error_pos = 0`,
`error_msg = "Unexpected character"`.

### Tokenizer tests (highlights)

- Empty input → one EOF; whitespace-only → one EOF.
- `SELECT` → SELECT + EOF; case variants; prefix cases (`selection`, `SEL`, `SE`, `S`).
- Full statement: `SELECT * FROM users WHERE id = 3;` → 10 exact spans.
- Grammar-free: `FROM SELECT , , ;` tokenizes without complaint.
- Errors: `SELECT@`, `@SELECT`, `SELECT 42 @ ;`, lone `!`, unterminated `'abc`.
- Robustness: `token_list_free(NULL)`; 10,000-token stress (10,001 tokens) under ASan.
- `token_type_name(TOKEN_SELECT)`, `(TOKEN_EOF)`, `((tokentype)999) == "UNKNOWN"`.

---

## 5. Chapter 3 — parser / AST: skeleton on disk

No grammar rule is implemented yet. `parse` currently returns `NULL` with
`"SELECT rule not implemented yet"` / `"INSERT rule not implemented yet"` for a valid keyword.
That is deliberate skeleton behavior, not a bug.

### Files

| File | Contents |
|---|---|
| `src/ast.h` | `Expr` / `Statement` tagged unions; every string is `(pointer, length)` into source |
| `src/util/arena.h` | `Arena { uint8_t *buf; size_t capacity; size_t used; }` |
| `src/util/arena.c` | aligned bump allocator; `arena_free(NULL)` safe; `arena_create(0)` returns NULL |
| `src/parser.h` | `ParseError { had_error, error_msg, error_pos }`; `parse(tokens, arena, out_err)` |
| `src/parser.c` | `Parser` cursor; `peek`/`advance`/`check`/`match`/`expect`; `statement`; error propagation |
| `tests/test_arena.c` | alignment, exhaustion without bumping `used`, zero capacity, oversize |
| `tests/test_parser.c` | tokenizer-error propagation, NULL inputs, empty statement |

### Lifetime chain (the chapter's load-bearing decision)

```text
source string  >  TokenList  >  AST arena
```

The AST borrows source bytes; the caller owns the arena; one `arena_free` releases every node.
Parse errors need no cleanup walk — that is why the arena earns its keep.

### Parser design

```c
typedef struct {
  const TokenList *tokens;
  size_t current;
  Arena *arena;
  ParseError *err;
} Parser;
```

- `peek` needs no bounds check on a successful token list because EOF is always present.
- `advance` refuses to move past EOF.
- `match` consumes only on a type match (optional `WHERE`).
- `expect` consumes or reports at the offending token (required `FROM`, table name).
- `parse` initializes `out_err` (or a local dummy if NULL), then checks in order:
  NULL tokens → NULL arena → `tokens->had_error` (copies message/position) → empty list.
- On an error every rule returns `NULL`; callers propagate explicitly. No macros hiding
  `return`.

### Why no rule stubs yet

`-Werror=unused-function` fires for a `static` function **defined but not called** and for a
`static` function **declared but never defined**. A full set of placeholders therefore cannot
compile. Rules are listed as a comment in `parser.c` and arrive one at a time with a failing
test; declaration + definition land together.

### Name trap already hit

The guide writes `TokenType`; this repo's enum is **`tokentype`**. The first skeleton build failed
on it. Trust disk over the guide.

### Grammar to implement (guide 2685-2693)

```text
statement  -> selectStmt | insertStmt
selectStmt -> "SELECT" columnList "FROM" IDENT ( "WHERE" expression )? ";"?
insertStmt -> "INSERT" "INTO" IDENT "VALUES" "(" literalList ")" ";"?
columnList -> "*" | IDENT ( "," IDENT )*
expression -> comparison
comparison -> primary ( ( "=" | "!=" | "<" | "<=" | ">" | ">=" ) primary )?
primary    -> NUMBER | STRING | IDENT
```

### Guide test list (2841-2859)

- `SELECT * FROM users;` → `STMT_SELECT`, table `users`, `column_count == 0`, `where == NULL`.
- `SELECT id, name FROM users;` → two columns in order.
- Trailing semicolon optional.
- `WHERE id = 3` → `EXPR_BINARY(OP_EQ, EXPR_COLUMN, EXPR_LITERAL_INT)`.
- Each comparison operator maps to the right `BinaryOp`.
- String literal in `WHERE` → `EXPR_LITERAL_STR`, not `EXPR_COLUMN`.
- `INSERT INTO users VALUES (1, 'bob', 'b@x.com');` → three values, right types.
- Errors: `SELECT FROM users;`, `SELECT * users;`, `SELECT * FROM;`,
  `INSERT INTO users VALUES (1, 'bob';` — each message names what was expected.
- Error position is the **offending token**, not end of input.
- Success and error paths both leak nothing; ASan checks every run.

---

## 6. Immediate next step (the plan)

1. Write the first failing parser test for `SELECT * FROM users;`.
2. Add `select_statement` + minimal `column_list` / table-name sequence.
3. Then: optional semicolon, `WHERE`/`comparison`/`primary`, `INSERT`.
4. Then: error-position tests, `arena_free` on both paths, `parser.c` include-list check.
5. Keep `notes/44-parser-ast.md`, `todo`, `ainotes.md`, and `notes/90-log.md` current; commit
   code + tests + notes together.

```mermaid
graph TD
  S["Skeleton: AST + arena + cursor"] --> R["SELECT * FROM users"]
  R --> C["column list: * or id, name"]
  C --> W["WHERE expression"]
  W --> P["primary: NUMBER / STRING / IDENT"]
  W --> B["comparison: binary op"]
  P --> I["INSERT ... VALUES (...)"]
  B --> I
  I --> E["error positions + leak check"]
```

---

## 7. Open bugs / cleanup (from `todo`)

- **DAP "port error" on the second laptop only.** A leftover `lua/plugins/dap-c.lua` defined a
  second `dap.adapters.codelldb` and won the load race; its `exepath("codelldb")` had no mason
  fallback. Fixed by moving it aside; `scripts/setup-nvim-dap.sh` step 3 now moves aside any such
  file. Primary machine verified clean. Details: `notes/23-debug-lazyvim-troubleshoot.md`.
- **CI has never run.** Workflow lives at `.github/workslows/ci.yml` — directory misspelled
  (`workslows`); GitHub only reads `.github/workflows/`. Rename it.
- `.vscode/` is gitignored; recreate from `notes/20-debugging-vscode.md` or commit a template.
- Second laptop: after `git pull`, run `make compile_commands` and add
  `vim.g.c_syntax_for_h = true` to `~/.config/nvim/init.lua`.
- Optional: switch `origin` to SSH so a locked keyring cannot break auto-push.
- Delete branch `rescue-a1ce250` and stale `stash@{0}` when confident.
- Delete stray `~/.config/nvim/dap.lua` on this machine (dead code; script now moves it aside).

---

## 8. Repo map

```text
AGENTS.md                 teaching doctrine (always in context)
ainotes.md                root knowledge map + routing table
current.md                ordered Chapter 2 road (Parts 1-10, all done)
tokenizer.md              graduated tokenizer hint bank
todo                      short actionable queue
notes/
  10-project-and-build.md
  20-debugging-vscode.md
  21-debugging-neovim.md
  22-reproduce-debugging.md
  23-debug-lazyvim-troubleshoot.md
  30-git.md
  40-tokenizer-contract.md
  41-tokenizer-state.md
  42-token-type-name.md
  43-list-push.md
  44-parser-ast.md          Chapter 3 skeleton (read this next)
  50-concepts-c.md
  60-open-items.md
  90-log.md                append-only history
src/
  minidb-c-guide.md        the spec
  main.c  repl.c/h
  tokenizer.c/h            Chapter 2, complete
  ast.h  parser.c/h        Chapter 3 skeleton
  util/arena.c/h           arena allocator
  util/hex.c/h
tests/
  test.h  test_main.c
  test_repl.c  test_tokenizer.c
  test_arena.c  test_parser.c
  scratch.c                tokenizer scratch main()
```

---

## 9. Session history compressed (2026-11-27 → 2026-11-30)

- Renamed `Token` fields to `token_string` / `token_length` / `source_index` (`0d0be1c`).
- Fixed the string span: `token_length = cursor_position - source_index` **before** consuming the
  closing quote; increment after (`8cb2461`).
- Diagnosed the "cognitive overload": three facts held at once — offset vs pointer vs byte,
  cursor is exclusive end at exit, length measured from `source_index`. The load-bearing fact is
  the cursor exit invariant.
- Explained/fixed the `error_pos` overwrite: the unguarded string push entered
  `tkn_list_add`'s allocation-failure branch and replaced the lexical error. Guard added, then
  tightened to `!had_error` on 2026-11-27 (`0854e76`).
- Fixed EOF's `token_string` to `input + cursor` (zero-length span at NUL); test-first.
- Proved `token_list_free(NULL)` is safe by reading the guard and C's `free(NULL)` no-op.
- Finished Chapter 2: `token_type_name` (27 cases, no `default:`), 10,000-token stress,
  `token_list_free(NULL)`, lone `!`, full-statement and grammar-free checkpoints (`a1eda26`).
- Proved the no-`default:` rationale with a three-value enum compiled under `-Werror=switch`;
  corrected the misconception that `default:` still lets a new enumerator fail the build.
- Created the Chapter 3 skeleton and 6 tests; first build failed on `TokenType` vs `tokentype`
  (`0854e76`).

---

## 10. Things that must not regress

- Token spans are not NUL-terminated; tests use `ASSERT_EQ_MEM`, not string equality.
- Error lists have **no EOF**; the parser must check `had_error` before rules.
- `source_index` is an offset, not a pointer or a byte.
- `token_string == input_string + source_index` for every token, including EOF.
- `token_type_name` keeps no `default:` so `-Wswitch` catches new enum members.
- Arena allocations are aligned to `_Alignof(max_align_t)`; `used` does not move on failure.
- `parser.c` must not include storage-layer headers; the parser knows shape, not meaning.
- ASan leak checking runs on every test; a failed assertion that aborts early can mask leaks in
  that test — run the full suite, not just the newest test.
