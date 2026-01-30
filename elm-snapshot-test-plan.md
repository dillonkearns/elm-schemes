# Elm Snapshot Test - Design Plan

## Vision

An Elm-native approval testing tool built on elm-pages, inspired by [Llewellyn Falco's ApprovalTests](https://approvaltests.com/) and [Emily Bache's teachings](https://leanpub.com/approval-testing-by-example).

**Core philosophy**: Leverage Elm's purity and elm-pages' BackendTask to create a snapshot testing experience that feels native to Elm while providing the powerful "approve the output" workflow that makes approval testing so effective for both legacy code and new development.

---

## Key Design Decisions

### 1. elm-pages as Foundation

Use elm-pages Script as the meta-framework. This gives us:

- **BackendTask** for file I/O (reading/writing snapshots) and command execution
- **Unified CLI** via `elm-pages run`
- **Elm-native experience** - no context switching to JS tooling
- **Future potential** for build-time analysis of test structure

### 2. Two Test Modes

| Mode | Use Case | API |
|------|----------|-----|
| **Pure** | Encoders, view functions, data transformations | `Snapshot.test : String -> (() -> String) -> Test` |
| **BackendTask** | CLI output, generated files, external tool results | `Snapshot.taskTest : String -> BackendTask FatalError String -> Test` |

The framework knows which tests need IO and can handle them appropriately.

### 3. ApprovalTests-Style File Workflow

Following Falco's original design:

- `.approved` files = golden master (committed to source control)
- `.received` files = actual output on failure (gitignored)
- Approval = reviewing and renaming `.received` → `.approved`

This is more explicit than Vitest's single `.snap` file approach and aligns with the approval testing philosophy.

### 4. Diff Library

Use [miniBill/elm-diff](https://github.com/miniBill/elm-diff) for computing and displaying differences. Features:

- Wu's O(NP) algorithm (efficient)
- `Similar` type for near-matches (whitespace differences)
- `diffWith` for custom equality functions
- Well-maintained

### 5. No Watch Mode (v1)

Manual re-runs for the initial version. Watch mode can be added later or achieved externally with tools like `watchexec`.

---

## API Design

### User's Perspective

```elm
-- tests/Snapshots.elm
module Snapshots exposing (main)

import BackendTask exposing (BackendTask)
import BackendTask.Custom
import Snapshot exposing (Test)


main : Snapshot.Program
main =
    Snapshot.program
        [ -- Pure Elm snapshot test
          Snapshot.test "User JSON encoding" <|
            \() ->
                User.encode { name = "Alice", age = 30 }
                    |> Json.Encode.encode 2

        -- BackendTask-powered test
        , Snapshot.taskTest "elm-review JSON output" <|
            BackendTask.Custom.run "elm-review"
                [ "--report=json" ]
                |> BackendTask.map .stdout

        -- Multiple related snapshots
        , Snapshot.describe "Date formatting"
            [ Snapshot.test "ISO format" <|
                \() -> Date.toIsoString sampleDate
            , Snapshot.test "human readable" <|
                \() -> Date.toHumanString sampleDate
            ]
        ]
```

### Module Structure

```
Snapshot
    program : List Test -> Program
    test : String -> (() -> String) -> Test
    taskTest : String -> BackendTask FatalError String -> Test
    describe : String -> List Test -> Test

Snapshot.Diff
    -- Re-exports or wraps miniBill/elm-diff
    -- Potentially adds ANSI color formatting for terminal output

Snapshot.Internal
    -- Implementation details, not exposed
```

---

## File Structure

### Project Layout

```
my-elm-project/
├── src/
├── tests/
│   ├── Snapshots.elm              # Test definitions
│   └── snapshots/                 # Generated snapshot files
│       ├── User_JSON_encoding.approved
│       ├── User_JSON_encoding.received    # Only on failure
│       ├── elm-review_JSON_output.approved
│       └── Date_formatting/
│           ├── ISO_format.approved
│           └── human_readable.approved
├── elm.json
└── .gitignore                     # Include *.received
```

### Snapshot File Naming

- Test name → filename: spaces and special chars replaced with `_`
- `describe` blocks create subdirectories
- Extension: `.approved` / `.received` (plain text, no `.txt`)

---

## Failure Behavior

### Scenario 1: Test Passes

```
$ elm-pages run tests/Snapshots.elm

✓ User JSON encoding
✓ elm-review JSON output
✓ Date formatting / ISO format
✓ Date formatting / human readable

4 passing
```

### Scenario 2: New Test (No Approved File)

```
$ elm-pages run tests/Snapshots.elm

✗ User JSON encoding

  New snapshot (no .approved file found)

  Received:
  ┌────────────────────────────────
  │ {
  │   "name": "Alice",
  │   "age": 30
  │ }
  └────────────────────────────────

  To approve this snapshot:
    elm-pages run tests/Snapshots.elm --approve "User JSON encoding"

  Or manually:
    mv tests/snapshots/User_JSON_encoding.received \
       tests/snapshots/User_JSON_encoding.approved

1 failing
```

### Scenario 3: Snapshot Mismatch

```
$ elm-pages run tests/Snapshots.elm

✗ User JSON encoding

  Snapshot mismatch:

    {
  -   "name": "Alice",
  +   "name": "Bob",
      "age": 30
    }

  To approve this change:
    elm-pages run tests/Snapshots.elm --approve "User JSON encoding"

1 failing
```

### Scenario 4: CI Mode

```
$ elm-pages run tests/Snapshots.elm --ci

✗ User JSON encoding - snapshot mismatch
✗ Date formatting / ISO format - no approved file

2 failing
Exit code: 1
```

Minimal output, no approval instructions (can't approve in CI).

---

## CLI Interface

```bash
# Run all snapshot tests
elm-pages run tests/Snapshots.elm

# Approve all pending/changed snapshots
elm-pages run tests/Snapshots.elm --approve

# Approve specific test
elm-pages run tests/Snapshots.elm --approve "User JSON encoding"

# CI mode (strict, minimal output)
elm-pages run tests/Snapshots.elm --ci

# List all snapshots and their status
elm-pages run tests/Snapshots.elm --list
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | All tests pass |
| 1 | One or more tests failed |

---

## Implementation Phases

### Phase 1: Core Foundation

**Goal**: Minimal working snapshot test runner

- [ ] Set up elm-pages script structure
- [ ] Implement `Snapshot.test` for pure Elm tests
- [ ] File I/O: read `.approved`, write `.received`
- [ ] Basic pass/fail logic
- [ ] Simple terminal output (no diff yet)

**Deliverable**: Can run pure Elm snapshot tests with manual file comparison

### Phase 2: Diff Display

**Goal**: Rich diff output in terminal

- [ ] Integrate miniBill/elm-diff
- [ ] ANSI color formatting for diffs
- [ ] Line-by-line diff display
- [ ] Handle `Similar` cases (whitespace-only changes)

**Deliverable**: Clear, colorful diff output on failures

### Phase 3: Approval Workflow

**Goal**: Streamlined approval experience

- [ ] `--approve` flag implementation
- [ ] `--approve "test name"` for selective approval
- [ ] `--ci` mode
- [ ] Clear messaging for all scenarios

**Deliverable**: Full ApprovalTests-style workflow

### Phase 4: BackendTask Tests

**Goal**: Support for IO-based tests

- [ ] Implement `Snapshot.taskTest`
- [ ] Handle BackendTask errors gracefully
- [ ] Timeout handling for long-running tasks

**Deliverable**: Can snapshot CLI output, file contents, etc.

### Phase 5: Polish & DX

**Goal**: Production-ready developer experience

- [ ] `describe` for grouping tests
- [ ] `--list` command
- [ ] Better error messages
- [ ] Documentation
- [ ] Example project

**Deliverable**: Ready for real-world use

---

## Future Considerations (Out of Scope for v1)

- **Watch mode**: Auto-rerun on file changes
- **Combinatorial testing**: `Permutations` module from original prototype
- **Custom reporters**: HTML output, JSON for tooling integration
- **Inline snapshots**: Store expected value in test file itself
- **Snapshot serializers**: Custom formatting for specific types
- **Interactive approval**: TUI for reviewing changes one-by-one
- **IDE integration**: VS Code extension for approving from editor

---

## Open Questions

1. **Snapshot directory location**: Configurable or always `tests/snapshots/`?
2. **Large snapshots**: Should we truncate display for very large outputs?
3. **Binary snapshots**: Support for images, PDFs, etc. (probably out of scope)
4. **Parallel test execution**: Worth the complexity for v1?

---

## References

- [ApprovalTests](https://approvaltests.com/) - Llewellyn Falco's original framework
- [Approval Testing by Example](https://leanpub.com/approval-testing-by-example) - Emily Bache's book
- [Vitest Snapshots](https://vitest.dev/guide/snapshot) - Modern JS snapshot testing
- [miniBill/elm-diff](https://github.com/miniBill/elm-diff) - Elm diff library
- [elm-pages Scripts](https://elm-pages.com/docs/scripts) - BackendTask scripting

---

*Plan authored: January 2025*
