# Code Pal for ABAP Cloud – Checks Overview

All 14 checks in `src/checks/`. Each one has:

- an **ATC check** object (`(cc4a)*.chko.json`), which is the name you see in ATC and in check variants
- an **implementing class** (`#cc4a#*.clas.abap`)

Rule names in the last column are section titles from the
[Clean ABAP style guide](https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md).

| # | ATC check | Class | Defect it finds (finding code) | Quick fix | Clean ABAP rule enforced |
|---|---|---|---|---|---|
| 1 | `/CC4A/ASSIGNMENT_CHAINING` | `/CC4A/EQUALS_SIGN_CHAINING` | One statement assigns a value to several variables, e.g. `a = b = c.` (`EQ_CHAIN`) | $\color{orange}\text{Yes: split into separate assignments}$ | Don't chain assignments |
| 2 | `/CC4A/AVOID_DB_ACCESS_IN_AUNIT` | `/CC4A/DB_ACCESS_IN_UT` | Database access inside unit test code (`DBACCIUT`) | $\color{orange}\text{No}$ | Testing: use test doubles to isolate the code under test from the database (e.g. via the SQL test environment) |
| 3 | `/CC4A/AVOID_DEFAULT_KEY` | `/CC4A/AVOID_DEFAULT_KEY` | Internal table declared `WITH DEFAULT KEY` (`DEFAULTKEY`) | $\color{orange}\text{Yes: change to }\texttt{WITH EMPTY KEY}$ | Avoid DEFAULT KEY |
| 4 | `/CC4A/AVOID_SELF_REFERENCE` | `/CC4A/AVOID_SELF_REFERENCE` | Unnecessary `me->` when using an instance attribute or method (`UNCSELFREF`) | $\color{orange}\text{Yes: remove }\texttt{me->}$ | Omit the self-reference `me` when calling an instance attribute or method |
| 5 | `/CC4A/AVOID_TEST_SEAM` | `/CC4A/AVOID_TEST_SEAM` | `TEST-SEAM` used (`TESTSEAMUS`) | $\color{orange}\text{No}$ | Use test seams as temporary workaround |
| 6 | `/CC4A/CHAIN_DECLARATIONS` | `/CC4A/CHAIN_DECLARATION` | Chained declarations such as `DATA: a TYPE i, b TYPE i.` A single `BEGIN OF … END OF` structure is not flagged. (`CHAINDECL`) | $\color{orange}\text{Yes: split into single declarations}$ | Do not chain up-front declarations |
| 7 | `/CC4A/CHECK_IN_ITERATION` | `/CC4A/CHECK_IN_ITERATION` | `CHECK` statement inside any iteration block (`LOOP`, `DO`, `WHILE`, …) (`C_I_I`) | $\color{orange}\text{Yes: replace with }\texttt{IF … CONTINUE}\text{, or move the condition into the }\texttt{LOOP}\text{'s }\texttt{WHERE}$ | Avoid CHECK in other positions (use CHECK only at the start of a method) |
| 8 | `/CC4A/CONSTANTS_INTERFACE` | `/CC4A/CHECK_CONSTANT_INTERFACE` | Interface that contains only constants (`CONS_INTF`) | $\color{orange}\text{No}$ | Prefer ENUM to constants interfaces |
| 9 | `/CC4A/METHOD_SIGNATURE` | `/CC4A/METHOD_SIGNATURE` | Seven method-signature issues, each switchable by a check parameter (see breakdown below) (`METH_SIGN1`–`METH_SIGN7`) | $\color{orange}\text{Partly}$ | Several "Methods → Parameters" rules (see below) |
| 10 | `/CC4A/MODERN` | `/CC4A/MODERN_LANGUAGE` | Obsolete or old-style statements (8 finding codes, see breakdown below) | $\color{orange}\text{Yes, for each finding}$ | Several "Language" rules (see below) |
| 11 | `/CC4A/PREFER_IS_NOT` | `/CC4A/PREFER_IS_NOT` | `NOT … IS …` conditions such as `IF NOT x IS INITIAL` (`NOTISCOND`) | $\color{orange}\text{Yes: rewrite as }\texttt{IS NOT}$ | Prefer IS NOT to NOT IS |
| 12 | `/CC4A/PREFER_METHODS` | `/CC4A/PREFER_METHODS` | Definition of a `FORM` routine (`C_FORM`) or a function module (`C_METHODS`) | $\color{orange}\text{No}$ | Prefer object orientation to procedural programming |
| 13 | `/CC4A/PROPER_BOOL_USAGE` | `/CC4A/PROPER_BOOL_EXPRESSION` | Three Boolean issues: `'X'`, `' '` or `SPACE` used instead of `abap_true`/`abap_false` (`BOOLV`); an `IF … ENDIF` that only sets a Boolean (`TRANS_XSD`); `IS (NOT) INITIAL` on a Boolean (`INITIAL`) | $\color{orange}\text{Yes, for each finding}$ | Use ABAP_TRUE and ABAP_FALSE for comparisons; Use XSDBOOL to set Boolean variables |
| 14 | `/CC4A/VARIABLE_SCOPE` | `/CC4A/SCOPE_OF_VARIABLE` | Variable declared inside a block (e.g. `IF`, `LOOP`) but used outside it (`SCOPE`) | $\color{orange}\text{Yes: move the declaration}$ | Don't use variables outside of the statement block they are declared in |

## Breakdown: `/CC4A/METHOD_SIGNATURE`

| Finding code | Defect | Clean ABAP rule |
|---|---|---|
| `METH_SIGN1` | Method mixes output parameter kinds (EXPORTING / CHANGING / RETURNING) | Use either RETURNING or EXPORTING or CHANGING, but not a combination |
| `METH_SIGN2` | More than one output parameter | Return, export, or change exactly one parameter |
| `METH_SIGN3` | Importing parameter of type Boolean | Split method instead of Boolean input parameter |
| `METH_SIGN4` | Optional importing parameter | Split methods instead of adding OPTIONAL parameters |
| `METH_SIGN5` | Public instance method that is not part of an interface | Public instance methods should be part of an interface |
| `METH_SIGN6` | Method with exactly one EXPORTING parameter | Prefer RETURNING to EXPORTING |
| `METH_SIGN7` | RETURNING parameter not named `RESULT` | Consider calling the RETURNING parameter RESULT |

## Breakdown: `/CC4A/MODERN`

| Finding code | Defect | Clean ABAP rule |
|---|---|---|
| `MOVE` | `MOVE` statement | Prefer functional to procedural language constructs |
| `TRANSLATE` | `TRANSLATE … TO UPPER/LOWER CASE` | Prefer functional to procedural language constructs |
| `LINE_EXIST` | `READ TABLE` / `LOOP AT … WHERE` used only to test whether a line exists or to get its index | Prefer LINE_EXISTS to READ TABLE or LOOP AT |
| `PREFER_NEW` | `CREATE OBJECT` | Prefer NEW to CREATE OBJECT |
| `CALL_METH` | `CALL METHOD` | Prefer functional to procedural calls |
| `METH_EXP` | Optional `EXPORTING` keyword in a functional method call | Omit the optional keyword EXPORTING |
| `EXP_REC` | `RECEIVING` in a method call | Omit RECEIVING |
| `TEXT_ASM` | Text assembled with `&&` | Use \| to assemble text |

## Notes

- **Check variants:** `/CC4A/CODE_PAL_FULL` contains all 14 checks. `/CC4A/CODE_PAL_REMOTE` contains all except `/CC4A/PREFER_METHODS`, which is the only check declared as not remote-enabled.
- **Silencing a finding:** every finding can be suppressed with a pseudo-comment `"#EC <name>`. The names are defined in each class's constructor (for example `"#EC DEFAULT_KEY` or `"#EC CHAIN_DECL_USAG`). `/CC4A/CHECK_META_DATA` also accepts the `CI_`-prefixed form.
- **Migration list is out of date:** `check_migration_list.md` still marks several items as "to be migrated" (scope of variable, CHECK in LOOP, CALL METHOD, NEW, line_exists, text assembly, …). The code above already implements them in `/CC4A/SCOPE_OF_VARIABLE`, `/CC4A/CHECK_IN_ITERATION` and `/CC4A/MODERN_LANGUAGE`.
- **Rule names:** these were mapped from each check's finding texts and the legacy Code Pal documentation. The mapping for `/CC4A/AVOID_DB_ACCESS_IN_AUNIT` is the loosest, because the style guide has no rule worded exactly as "no database access in unit tests".
