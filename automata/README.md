# COOL Lexer Automata

These standalone Mermaid diagrams document the regex-based lexer in `src/cool_lexer/lexer.py`. Each diagram is diagram-as-code and renders in GitHub.

- [Master scanner](scanner.md): matching, rule actions, and end of input.
- [Ignored input](ignored-input.md): newlines, whitespace, and comments.
- [Strings](strings.md): closed and unterminated string literals.
- [Words, numbers, and operators](words-numbers-operators.md): keywords/identifiers, integers, assignment, and operators.
- [Punctuation and errors](punctuation-errors.md): single-character punctuation and the mismatch fallback.

The rule diagrams are grouped for readability; together they cover every pattern in `_TOKEN_SPECS`.
