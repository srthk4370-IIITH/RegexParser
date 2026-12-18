# RegexParser

A regular expression engine written from scratch in Python. No `re`, no backtracking. It parses the pattern, builds a Thompson NFA, converts that to a DFA by subset construction, and then matches each word in one pass.

## Run it

Needs Python 3.14 or newer.

Give it a pattern on the first line of stdin and the words to test on the lines after. It prints the words that match.

```bash
printf 'a(b|c)*d\nabd acd abcbcd axd\n' | python regexpert.py
```

```
abd
acd
abcbcd
```

Read from a file instead:

```bash
python regexpert.py < input.txt
```

Add `--debug` to print the DFA it built, state by state.

```bash
printf 'ab*\nab abb a b\n' | python regexpert.py --debug
```

## Syntax

| Pattern | Meaning |
|---|---|
| `ab` | concatenation, inserted implicitly between adjacent symbols |
| `a\|b` | alternation |
| `a*` | zero or more |
| `a+` | one or more |
| `a?` | zero or one |
| `(...)` | grouping |
| `\.` | escape, for a literal operator |

Character classes such as `[abc]` are not working yet: the program hangs on them.

A malformed pattern prints `Parse Error` to stderr and exits with status 1.

## How it works

| File | Stage |
|---|---|
| `parser.py` | inserts implicit concatenation, then shunting-yard to postfix |
| `node.py` | the syntax node |
| `nfa.py` | Thompson construction, with epsilon transitions |
| `dfa.py` | subset construction over the epsilon closures, and the matcher |
| `regexpert.py` | the entry point |

Matching is linear in the length of the input, because the DFA is built once and every word walks it a single character at a time.
