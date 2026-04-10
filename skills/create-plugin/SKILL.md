---
name: create-plugin
description: Scaffold a new FoldingText extension plugin with manifest.json, main.js, style.css, and README.md
user_invocable: true
---

Create a new FoldingText extension plugin. Ask the user for a name if not provided as an argument.

## Instructions

1. Ask for the plugin name if not provided (e.g., "Word Counter", "Auto Save")
2. Generate a folder name by lowercasing and hyphenating: "Word Counter" → "word-counter.ftplugin"
3. Generate an identifier: "Word Counter" → "com.foldingtext.extensions.wordcounter"
4. Create the `.ftplugin` folder in the `plugins/` directory with these files:

### manifest.json

```json
{
  "identifier": "<generated-identifier>",
  "name": "<Plugin Name>",
  "version": "1.0.0",
  "description": "<ask user or generate from name>",
  "engines": {
    "foldingtext": ">=3.0.0"
  },
  "categories": ["productivity"]
}
```

### main.js

Use modern JavaScript patterns:
- `const`/`let` (never `var`)
- Arrow functions for all callbacks
- Always include `{ }` on if/else/for/while
- Use `identifier: PLUGIN_ID` on all `Extensions.add*()` calls (name is auto-generated)
- Include `remove` callbacks on addInit/addEditorChange/addTreeChanged for proper cleanup
- No optional chaining (`?.`) — use explicit `&&` checks instead

Skeleton:

```javascript
// ─── <Plugin Name> ──────────────────────────────────────────────────────────
//
// <Description>
//
// ─────────────────────────────────────────────────────────────────────────────

Extensions.addInit({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    // Initialize plugin state here
  },
  remove: () => {
    // Clean up DOM elements, intervals, etc.
  },
});

Extensions.addCommand({
  identifier: PLUGIN_ID,
  name: '<Plugin Name>',
  description: '<Description>',
  performCommand: (editor) => {
    // Command logic here
  },
});
```

### style.css

Empty with a comment header. Add dark mode variant if the plugin creates UI:

```css
/* <Plugin Name> styles */

/* body.dark .my-class { } */
```

### README.md

Brief description, usage instructions, and installation path.

## Rules

- The `plugins/` directory is at the repo root: `/Users/croy/Library/CloudStorage/Dropbox-Personal/Developer/DoubleDogSoftware/FoldingText/FoldingText-3/plugins/`
- Never use `var` — use `const` or `let`
- Never use `function` keyword — use arrow functions
- Never use optional chaining (`?.`) — use `&&` checks
- Always wrap if/else/for/while bodies in `{ }`
- Always include `identifier: PLUGIN_ID` on extension registrations
- Do NOT include explicit `name` on addInit/addEditorChange/addTreeChanged — it's auto-generated from identifier + extension point
- DO include `name` on addCommand (it's the display name in Run Command menu)
