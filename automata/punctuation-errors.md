# Punctuation and Fallback

Each punctuation rule accepts exactly one character. `MISMATCH` is the final catch-all for any non-newline character not accepted by an earlier rule.

```mermaid
flowchart LR
    S([Start]) -->|"("| LP((LPAREN))
    S -->|")"| RP((RPAREN))
    S -->|comma| COMMA((COMMA))
    S -->|left brace| LB((LBRACE))
    S -->|right brace| RB((RBRACE))
    S -->|semicolon| SEMI((SEMICOLON))
    S -->|otherwise, non-newline| ERR([MISMATCH error])
```
