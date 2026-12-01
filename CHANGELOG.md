# Changelog

## Unreleased

- Inline event handlers: `onClick: func() { … }` is highlighted as Go inside
  the braces, and event completions now offer handler values and an inline
  function with the event's payload.
- The README follows the language's string rule: a string property needs
  quotes, and a bare name reads a setup or loop variable.
- The README documents `parent.state.*` state reads and the `focusable`
  common property.

## 0.2.1

- `parent` reads as a namespace in an expression, and `nil` as a null literal.
- The README lists the language server's parent navigation, references, rename,
  document highlight and import links.

## 0.2.0

- The extension icon (a 128×128 PNG of the goi mark) and the `.goi` language
  icon, so the extension page and the Extensions view show the logo.

## 0.1.0

- First release: the `goi` language, the TextMate grammar, the language
  configuration and the `goipls` language client with diagnostics, completion,
  hover, outline, formatting, code actions and go-to-definition.
