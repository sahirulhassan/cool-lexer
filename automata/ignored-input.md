# Newlines, Whitespace, and Comments

`NEWLINE` accepts CRLF as one newline, or a single CR or LF. Whitespace requires at least one space or tab. A comment consumes everything after `//` up to—but not including—the next newline.

```mermaid
flowchart LR
    S([Start]) -->|CR| CR((NEWLINE: CR))
    CR -->|LF| CRLF((NEWLINE: CRLF))
    S -->|LF| LF((NEWLINE: LF))
    S -->|space or tab| WS((WHITESPACE))
    WS -->|space or tab| WS
    S -->|slash| SLASH((OPERATOR: /))
    SLASH -->|slash| COMMENT((COMMENT))
    COMMENT -->|not CR or LF| COMMENT
```
