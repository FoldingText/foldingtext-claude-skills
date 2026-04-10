---
name: create-theme
description: Scaffold a new FoldingText editor theme plugin with all 80+ color tokens
user_invocable: true
---

Create a new FoldingText theme plugin. Ask the user for a theme name and whether it's light or dark if not provided.

## Instructions

1. Ask for the theme name if not provided (e.g., "Ocean Blue", "Midnight Purple")
2. Ask if it's a light or dark theme
3. Generate a folder name: "Ocean Blue" → "ocean-blue-theme.ftplugin"
4. Generate an identifier: "Ocean Blue" → "com.foldingtext.theme.oceanblue"
5. Ask the user to describe the aesthetic (e.g., "cool blues with warm accents", "high contrast monochrome") and generate appropriate colors
6. Create the `.ftplugin` folder in the `plugins/` directory with these files:

### manifest.json

```json
{
  "identifier": "<generated-identifier>",
  "name": "<Theme Name>",
  "version": "1.0.0",
  "description": "<Light/Dark> theme for FoldingText",
  "engines": {
    "foldingtext": ">=3.0.0"
  },
  "categories": ["theme"]
}
```

### main.js

Use modern JavaScript. The theme must call `Extensions.addTheme()` with all relevant color tokens:

```javascript
// ─── <Theme Name> ───────────────────────────────────────────────────────────
//
// <Description>
//
// ─────────────────────────────────────────────────────────────────────────────

Extensions.addTheme({
  identifier: PLUGIN_ID,
  name: '<Theme Name>',
  dark: <true|false>,
  colors: {
    // Editor chrome
    bg: '<color>',
    fg: '<color>',
    caretColor: '<color>',
    selectionBg: '<color>',
    activeLine: '<color>',
    gutterBg: '<color>',
    gutterBorder: '<color>',
    gutterFg: '<color>',

    // Markdown
    keyword: '<color>',
    lead: '<color>',
    link: '<color>',
    horizontalRule: '<color>',
    codeBg: '<color>',
    codeBlockBg: '<color>',
    blockquoteColor: '<color>',
    blockquoteBorder: '<color>',
    metadataKey: '<color>',
    metadataValue: '<color>',
    metadataColor: '<color>',

    // Tasks
    doneFg: '<color>',
    overdueBg: '<color>',
    overdueBorder: '<color>',

    // Filter & Focus
    matchBg: '<color>',
    matchBorder: '<color>',
    filterFoldColor: '<color>',
    filterFoldBg: '<color>',
    focusBoundaryColor: '<color>',
    focusBoundaryBg: '<color>',
    focusBoundaryBorder: '<color>',

    // Folds
    foldBg: '<color>',
    foldFg: '<color>',
    foldHover: '<color>',

    // Search
    searchMatchBg: '<color>',
    searchMatchCurrentBg: '<color>',

    // Code syntax
    modeKeyword: '<color>',
    modeAtom: '<color>',
    modeNumber: '<color>',
    modeDef: '<color>',
    modeVariable: '<color>',
    modeVariable2: '<color>',
    modeVariable3: '<color>',
    modeComment: '<color>',
    modeString: '<color>',
    modeString2: '<color>',
    modeMeta: '<color>',
    modeQualifier: '<color>',
    modeBuiltin: '<color>',
    modeBracket: '<color>',
    modeTag: '<color>',
    modeAttribute: '<color>',
    modeProperty: '<color>',
    modeOperator: '<color>',
    modeError: '<color>',

    // Leap panel
    leapPanelBg: '<color>',
    leapPanelBorder: '<color>',
    leapLabelColor: '<color>',
    leapInputBg: '<color>',
    leapInputBorder: '<color>',
    leapInputColor: '<color>',
    leapInputFocus: '<color>',
    leapHintColor: '<color>',

    // Field editor
    fieldEditorBg: '<color>',
    fieldEditorBorder: '<color>',
    fieldEditorInputBg: '<color>',
    fieldEditorInputBorder: '<color>',
    fieldEditorInputColor: '<color>',
    fieldEditorInputFocus: '<color>',
    fieldEditorLabelColor: '<color>',
    fieldEditorHintColor: '<color>',

    // Tables
    tableBorder: '<color>',
    tableHeaderBg: '<color>',
    tableStripeBg: '<color>',

    // Other
    spellingColor: '<color>',
    currentSyntaxBg: '<color>',
  }
});
```

### README.md

Brief description with color palette highlights.

## Color Guidelines

**For light themes:**
- `bg`: white or very light (#fafafa - #ffffff)
- `fg`: dark gray (#222 - #444)
- `activeLine`: very subtle highlight (rgba with 0.03-0.06 opacity)
- `keyword`/`lead`: medium gray (#888 - #aaa)
- `doneFg`: light gray (#b0b0b0)
- Code syntax: saturated but not neon colors

**For dark themes:**
- `bg`: dark (#1a1a1a - #2a2a2a)
- `fg`: light gray (#c0c0c0 - #e0e0e0)
- `activeLine`: very subtle highlight (rgba white with 0.03-0.06 opacity)
- `keyword`/`lead`: dim gray (#555 - #666)
- `doneFg`: dim gray (#505050 - #606060)
- Code syntax: muted, easy on the eyes — not fully saturated

**Common patterns:**
- Use `rgba()` for backgrounds that need transparency (activeLine, codeBg, matchBg)
- Accent color should be consistent across link, caretColor, filterFoldColor, leapInputFocus, fieldEditorInputFocus
- overdueBg/overdueBorder should use red tones
- searchMatchBg should use yellow/orange tones

## Reference Themes

Look at these existing themes for inspiration:
- `plugins/foldingtext-theme.ftplugin/main.js` — comprehensive light & dark pair
- `plugins/dracula-theme.ftplugin/main.js` — popular dark theme
- `plugins/one-dark-theme.ftplugin/main.js` — Atom-inspired dark theme
- `plugins/solarized-light-theme.ftplugin/main.js` — Solarized palette

## Rules

- The `plugins/` directory is at the repo root
- Never use `var` — use `const` or `let`
- Never use optional chaining (`?.`)
- Always use hex colors (#rrggbb) or rgba() — no named colors
- All color values must be strings
- Generate colors that work well together — test contrast ratios mentally
- Include ALL color tokens listed above — don't skip any
