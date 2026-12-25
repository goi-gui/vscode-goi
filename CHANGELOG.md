# Changelog

## 0.45.0

- Follows goi v0.45.0. `Kbd` with its `keys` shortcut highlights as an element
  and property, and `router.param("name")` / `router.query("name")` highlight
  as router reads.
- The language server follows goi v0.45.0: completion and hover for `Kbd`,
  fuzzy `Select` search, `router.param`/`router.query`, and the removed
  `Map.reverseTileColors` property is no longer offered.
- `router.back` keeps forward history for `router.forward`, and `goi install` /
  `goi uninstall` are available in the CLI.

## 0.44.0

- Follows goi v0.44.0. `CommandPalette` commands can be declared in the design
  as `Command` children with `label`, `detail`, `icon`, `shortcut`, `keywords`
  and the `run` event; `run` highlights as an event handler and `Command` as an
  element.
- The grammar handles variadic inline functions (`func(xs ...string) { … }`)
  and indexed values (`items[0]`, `map[key]`).
- The language server follows goi v0.43.2–v0.44.0: completion and hover for
  `Command` inside `CommandPalette`, `referer` on `Video` and `Audio`, and the
  v0.43.3 editor fixes. Go code follows the renamed `ui.M3LightTheme()` and
  `ui.M3DarkTheme()` constructors and the new `ui.OSLightTheme()` /
  `ui.OSDarkTheme()` desktop-accent schemes.
- The grammar covers the same `.goi` additions, with `run` highlighted as an
  event handler.

## 0.43.1

- Follows goi v0.43.1 and the current `.goi` schema. `router` completes and
  hovers the Router actions (`push`, `replace`, `replaceAll`, `reset`, `openURL`,
  `back`, `forward`) in design values, setup blocks and inline handlers, and
  `router.push` / `router.back` highlight as namespace and action.
- The language server covers the components and properties added since 0.41.7:
  `Router`/`Route`, `DrawerWrapper` with its `$leading`/`$trailing` slots, the
  newer input, container, navigation, media, map and chart elements, new common
  accessibility properties, `keyboardType`, `autofill`, `barIcons`, `keepAlive`,
  editable/scrollable `Code` options, and the `app` inset and text-scale globals.

## 0.41.7

- Follows goi v0.41.7 and the current `.goi` syntax: `in`/`out` enter/exit
  effects (`fade`, `fly`, `scale`, `slide`, `blur`) are highlighted, and
  `spring` is recognised in transitions and effect easings.
- The i18n value builtins `tn`, `tg`, `formatNumber`, `formatPercent`,
  `formatCurrency` and `formatDate` highlight as builtins alongside `formatf`
  and `t`.

## 0.41.2

- Follows goi v0.41.2. The language server completes and hovers the new `flip`
  common property: the duration that opens the room around `in` and `out` and
  slides a keyed row to a slot a fill moved it to.
- `Skeleton` offers `variant: shimmer` (the default band) and `variant: pulse`.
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
