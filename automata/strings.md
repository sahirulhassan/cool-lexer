# String Literals

An empty string is accepted by moving directly from the opening quote to the closing quote. If the closing quote is missing, `UNTERMINATED_STRING` consumes the opening quote and content up to newline or EOF, then raises `LexicalError`.

```mermaid
flowchart LR
    S([Start]) -->|quote| BODY[Inside string]
    BODY -->|any character except quote, CR, or LF| BODY
    BODY -->|quote| OK((STRING_LITERAL))
    BODY -.->|CR, LF, or EOF before closing quote| ERR([UNTERMINATED_STRING error])
```
