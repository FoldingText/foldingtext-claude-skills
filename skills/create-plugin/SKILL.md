---
name: create-plugin
description: Scaffold a new FoldingText extension plugin with manifest.json, main.js, style.css, and README.md. Asks which extension points to include.
user_invocable: true
---

Create a new FoldingText extension plugin. Ask the user for a name if not provided as an argument, then ask which extension points they need.

## Instructions

1. Ask for the plugin name if not provided (e.g., "Word Counter", "Auto Save")
2. Ask for a brief description of what the plugin does
3. Ask which extension points they need from this list (they can pick multiple):

### Available Extension Points

**Lifecycle:**
- `addInit` — called once when plugin loads (always included)
- `addDocumentLoaded` — called when document content is replaced

**Commands:**
- `addCommand` — register a command in Edit > Run Command (always included)

**Document & Selection:**
- `addEditorChange` — called on every text change (typing, paste, undo)
- `addTreeChanged` — called when document tree re-syncs
- `addSelectionDidChange` — called when cursor/selection moves
- `addCurrentWordDidChange` — called when word under cursor changes
- `addWillPerformCommand` — called before a command executes (return false to cancel)

**Rendering:**
- `addRenderNode` — add widgets to visible lines (inline, end-of-line, before-line, line class)

**Timer:**
- `addClockTick` — called every second (for timers, countdowns, auto-refresh)

**Options & State:**
- `addOption` — persistent option with default value and change handler
- `addState` — save/restore plugin state with the document

**Styling:**
- `addStyle` — inject CSS (prefer style.css file instead)

**Classification:**
- `addMode` — register a custom document mode (e.g., .alarm, .calc)
- `addClassifier` — add custom node classifier to taxonomy

**Snippets:**
- `addSnippet` — text expansion (type shortcut + Tab)

**Viewport:**
- `addViewPortNodesChanged` — viewport scroll/resize
- `addNodePathDidChange` — filter query changes

4. Generate the plugin files based on their choices.

## File Generation

### Folder structure

Place in `plugins/` directory:
```
<name>.ftplugin/
  manifest.json
  main.js
  style.css
  README.md
```

### manifest.json

```json
{
  "identifier": "com.foldingtext.extensions.<safename>",
  "name": "<Plugin Name>",
  "version": "1.0.0",
  "description": "<description>",
  "engines": { "foldingtext": ">=3.0.0" },
  "categories": ["productivity"]
}
```

### main.js patterns for each extension point

Always start with a header comment and state variables:

```javascript
// ─── <Plugin Name> ──────────────────────────────────────────────────────────
//
// <Description>
//
// ─────────────────────────────────────────────────────────────────────────────
```

**addInit** (always include):
```javascript
Extensions.addInit({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    // Initialize plugin state
  },
  remove: () => {
    // Clean up DOM elements, intervals, etc.
  },
});
```

**addCommand** (always include at least one):
```javascript
Extensions.addCommand({
  identifier: PLUGIN_ID,
  name: '<Plugin Name>',
  description: '<Description>',
  // keymap: 'Ctrl-Shift-X',
  performCommand: (editor) => {
    // Command logic
  },
});
```

**addEditorChange**:
```javascript
Extensions.addEditorChange({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    // React to text changes
  },
  remove: () => {
    // Clean up
  },
});
```

**addTreeChanged**:
```javascript
Extensions.addTreeChanged({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    const tree = editor.tree();
    // Walk tree nodes
  },
  remove: () => {
    // Clean up
  },
});
```

**addSelectionDidChange**:
```javascript
Extensions.addSelectionDidChange({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    const selected = editor.selectedText();
    // React to selection change
  },
});
```

**addRenderNode**:
```javascript
Extensions.addRenderNode({
  identifier: PLUGIN_ID,
  handleEvent: (editor, node, nodeRenderer) => {
    // nodeRenderer.renderLineWidget(dom, {})      — after line
    // nodeRenderer.renderBeforeLineWidget(dom)     — before line
    // nodeRenderer.renderInlineWidget(loc, len, dom) — replace text
    // nodeRenderer.addLineClass('my-class')        — add CSS class to line
  },
});
```

**addClockTick**:
```javascript
Extensions.addClockTick({
  identifier: PLUGIN_ID,
  handleEvent: (editor, clockDate) => {
    // Fires every second. clockDate is a Date object.
  },
});
```

**addOption**:
```javascript
Extensions.addOption({
  identifier: PLUGIN_ID,
  name: '<optionName>',
  default: true,
  onChange: (editor) => {
    const value = editor.option('<optionName>');
    // React to option change
  },
});
```

**addState**:
```javascript
Extensions.addState({
  writeState: (editor, state) => {
    state.myPluginData = { /* data to save */ };
  },
  readState: (editor, state) => {
    if (state.myPluginData) {
      // Restore saved data
    }
  },
});
```

**addMode**:
```javascript
Extensions.addMode({
  identifier: PLUGIN_ID,
  name: '<modename>',
});
```

**addSnippet**:
```javascript
Extensions.addSnippet({
  '<shortcut>': '<expansion>',
  '<shortcut2>': () => new Date().toLocaleDateString(),
});
```

**addDocumentLoaded**:
```javascript
Extensions.addDocumentLoaded({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    // Document content was replaced
  },
});
```

**addWillPerformCommand**:
```javascript
Extensions.addWillPerformCommand((editor, commandName) => {
  // Return false to cancel the command
});
```

**addCurrentWordDidChange**:
```javascript
Extensions.addCurrentWordDidChange({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    // Word under cursor changed
  },
});
```

**addViewPortNodesChanged**:
```javascript
Extensions.addViewPortNodesChanged({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    // Viewport scrolled or resized
  },
});
```

**addNodePathDidChange**:
```javascript
Extensions.addNodePathDidChange({
  identifier: PLUGIN_ID,
  handleEvent: (editor) => {
    // Filter query changed
  },
});
```

**addClassifier**:
```javascript
Extensions.addClassifier({
  identifier: PLUGIN_ID,
  classify: (text, state, previousState) => {
    // Custom classification logic
  },
  attributesToClear: [],
});
```

### Editor Object API (for reference when generating code)

```javascript
editor.selectedText()                    // Current selection text
editor.replaceSelection(text, placement) // Replace selection ('around' keeps selected)
editor.textContent()                     // Full document text
editor.setTextContent(text)              // Replace entire document
editor.tree()                            // Document tree
editor.selectedRange()                   // { from, to, startNode, endNode, forEachNodeInRange(fn) }
editor.performCommand(name, opts)        // Execute named command
editor.option(name)                      // Read option value
editor.setOption(name, value)            // Write option value
editor.focus()                           // Focus editor
editor.isNative()                        // true in macOS app
```

### Node Object API (for renderNode and tree walking)

```javascript
node.type()              // 'heading', 'body', 'unordered', 'ordered', 'empty', etc.
node.mode()              // 'todo', 'alarm', custom mode, or null
node.modeContext()       // Inherited mode from ancestor
node.text()              // Line text (without syntax)
node.line()              // Raw line text
node.lineNumber()        // 0-indexed line number
node.typeIndentLevel()   // Indent level (1 for H1, 2 for H2)
node.tags()              // { done: '2024-01-01', today: true }
node.hasTag(name)        // Boolean
node.links()             // [{ linkLabel, linkTarget, isImage }]
node.children()          // Child nodes array
node.hasChildren()       // Boolean
node.nextLineNode()      // Next line in document order
node.parent              // Parent node
node.firstChild          // First child
node.nextSibling         // Next sibling
```

### Native Bridge (when editor.isNative())

```javascript
nativeModules.ui.notification({ title, subtitle, body })
nativeModules.ui.readFileAsDataURL({ path })
nativeModules.ai.checkAvailability()
nativeModules.ai.respond({ prompt, instructions })
nativeModules.core.openLink({ url, inBackground })
```

### style.css

If the plugin creates DOM elements, include CSS with dark mode:

```css
/* <Plugin Name> styles */
.my-element {
  position: fixed;
  bottom: 0.5rem;
  right: 1.5rem;
  /* ... */
}

body.dark .my-element {
  /* dark mode overrides */
}
```

### README.md

```markdown
# <Plugin Name>

<Description>

## Usage

| Shortcut | Command | Description |
|----------|---------|-------------|
| — | <Command Name> | <What it does> |

## Installation

Drag the `<name>.ftplugin` folder onto the Extensions sidebar in FoldingText.
```

## Rules

- Plugin directory: `/Users/croy/Library/CloudStorage/Dropbox-Personal/Developer/DoubleDogSoftware/FoldingText/FoldingText-3/plugins/`
- Never use `var` — use `const` or `let`
- Never use `function` keyword — use arrow functions
- Never use optional chaining (`?.`) — use explicit `&&` checks
- Always wrap if/else/for/while bodies in `{ }`
- Always include `identifier: PLUGIN_ID` on all extension registrations
- Do NOT include explicit `name` on addInit/addEditorChange/addTreeChanged/etc — name is auto-generated from identifier + extension point
- DO include `name` on addCommand — it's the display name in Run Command
- DO include `name` on addOption — it's the option key for persistence
- Always include `remove` callbacks on addInit, addEditorChange, addTreeChanged for DOM cleanup
- For DOM elements: create in addInit, remove in remove callback, use class names from style.css
- For intervals/timeouts: store the ID, clear in remove callback
