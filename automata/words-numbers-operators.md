# Words, Numbers, Assignment, and Operators

The word automaton accepts the whole letter sequence before a keyword lookup. Integer and operator paths share the optional leading minus: a digit after `-` makes an integer; otherwise `-` is an operator. Multi-character operators are accepted in preference to their one-character prefixes.

```mermaid
flowchart LR
    S([Start]) -->|colon| C1[One colon]
    C1 -->|colon| C2[Two colons]
    C2 -->|equals| ASSIGN((ASSIGN: ::=))

    S -->|digit| INT((INT_LITERAL))
    S -->|minus| MINUS((OPERATOR: -))
    MINUS -->|digit| INT
    INT -->|digit| INT

    S -->|letter| WORD((WORD))
    WORD -->|letter| WORD
    WORD -.-> LOOKUP[KEYWORDS lookup, else IDENTIFIER]

    S -->|equals| EQ((OPERATOR: =))
    EQ -->|equals| EQEQ((OPERATOR: ==))
    S -->|exclamation| BANG[Not yet accepted]
    BANG -->|equals| NE((OPERATOR: !=))
    S -->|greater-than| GT((OPERATOR: greater-than))
    GT -->|equals| GE((OPERATOR: greater-than-or-equal))
    S -->|less-than| LT((OPERATOR: less-than))
    LT -->|equals| LE((OPERATOR: less-than-or-equal))
    S -->|plus, asterisk, or slash| OTHER((OPERATOR))
```

`digit` means `[0-9]`, `letter` means `[A-Za-z]`. `OPERATOR` lexemes become `IDENTIFIER` tokens in this implementation. A lone `!`, a partial `::`, or any other unmatched character falls through to `MISMATCH` (except newline, which has its own rule).
