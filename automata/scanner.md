# Master Scanner

At each position the master regex chooses the first matching rule, advances past the lexeme, and either skips it, emits a token, or aborts with an error.

```mermaid
flowchart TD
    A([Start at current position]) --> B{A rule matches?}
    B -- No --> X([LexicalError])
    B -- Yes --> C[Choose matching named rule]
    C --> D[Advance to match.end]
    D --> E{Rule action}
    E -- NEWLINE --> F[Increment line]
    E -- WHITESPACE or COMMENT --> G[Skip lexeme]
    E -- Valid token --> H[Create token]
    E -- UNTERMINATED_STRING or MISMATCH --> X
    F --> I{More input?}
    G --> I
    H --> I
    I -- Yes --> A
    I -- No --> J([Append END_OF_INPUT])
```
