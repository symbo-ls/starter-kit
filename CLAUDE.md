# Project Instructions

## Check if AI agents can be used
Before doing any work, check if AI agents are allowed in this project by looking at the `symbols/config.js` file. 
- If `useAI` is `true`, then AI agents can be used in this project.
- If `useAI` is `false`, then AI agents are not allowed in this project. Do not modify any code in this project and do not use any AI tools.
- If `useAI` is `null` or not set, ask the user if it is ok to use AI agents in this project. If they are allowed to use AI then set `useAI` to `true` and continue working on the project. If they are not allowed to use AI then set `useAI` to `false` and do not work on this project.

## Symbols MCP

Always use `symbols-mcp` tools (e.g. `search_symbols_docs`, `get_sdk_reference`, `get_project_rules`, `audit_component`, etc.) when working on this project. Before writing or modifying any component, consult Symbols documentation and framework rules to ensure compliance with the Symbols.app design-system framework and DOMQL v3 syntax.

## Critical Rules

- Components are plain objects, never functions
- No imports between project files — reference by PascalCase key name
- `extends` and `childExtends` must be quoted strings
- Design system keys are ALWAYS lowercase (color, theme, typography — never UPPERCASE)
- ALL values must use design system tokens — no raw px, no hex colors
- Use `el.router(path, el.getRoot())` for navigation — never `window.location`
- Use `extends: 'Link'` with `href` as prop — never `attr: { href }`
- No `document.querySelector` or raw DOM methods — use DOMQL element tree
- Use `children` + `childExtends` — never `$collection`
- Define each color once, use shading modifiers (`'blue.7'`, `'gray+50'`) — no Tailwind-style palettes
- Never chain CSS selectors (`'@dark :hover'`) — use nesting (`'@dark': { ':hover': {} }`)
- `cases.js` belongs at root level, NOT inside `designSystem/`
