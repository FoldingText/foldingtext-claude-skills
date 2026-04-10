# FoldingText Claude Code Skills

Claude Code skills for creating [FoldingText](https://www.foldingtext.com) extensions, plugins, and themes.

## Install

```bash
claude plugin marketplace add foldingtext/foldingtext-claude-skills
claude plugin install foldingtext-skills
```

## Skills

### `/create-plugin`

Scaffold a new FoldingText extension plugin with `manifest.json`, `main.js`, `style.css`, and `README.md`.

```
/create-plugin Word Counter
```

Generates a complete plugin in the `plugins/` directory with:
- Modern JavaScript (const/let, arrow functions)
- Proper extension point registration with cleanup callbacks
- Dark mode CSS support

### `/create-theme`

Scaffold a new FoldingText editor theme with all 80+ color tokens.

```
/create-theme Ocean Blue
```

Generates a theme plugin with:
- All color tokens (editor chrome, markdown, tasks, code syntax, UI panels, etc.)
- Colors generated based on your aesthetic description
- Light and dark mode guidelines

## About FoldingText

FoldingText is a Markdown editor for macOS with an outline editor, todo lists, and a powerful extension system. Learn more at [foldingtext.com](https://www.foldingtext.com).

## Links

- [FoldingText Extension API](https://www.foldingtext.com/sdk)
- [Extension Examples](https://github.com/FoldingText/foldingtext.next/tree/main/plugins)
- [Developer SDK](https://www.npmjs.com/package/@foldingtext3/sdk)
