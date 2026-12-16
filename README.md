# Luma Language Syntax Highlighting for VS Code

A lightweight Visual Studio Code extension that provides syntax highlighting for the **Luma** programming language (`.luma` files).

## Highlighted Language Features

- **Control & Declaration Keywords:** `make`, `input`, `output`, `mission`, `whenever`, `otherwise`, `repeat`, `send`
- **Data Types:** `num`, `decimal`, `text`
- **Literals:** Whole numbers (`20`), decimals (`1.72`), double-quoted strings (`"Amina"`) with escape sequences, and booleans (`true`, `false`)
- **Operators:** Arithmetic (`+`, `-`, `*`, `/`, `%`), comparison (`==`, `!=`, `<`, `<=`, `>`, `>=`), logical (`&&`, `||`, `!`), and assignment (`=`)
- **Comments:** Single-line (`// ...`) and multi-line block comments (`/* ... */`)

## Project Structure

```text
luma-vscode-syntax/
├── package.json                  # Registers the Luma language ID, .luma file extension, and grammar path
├── syntaxes/
│   └── luma.tmLanguage.json      # TextMate regex grammar rules mapping Luma tokens to highlight scopes
└── README.md                     # Documentation and installation instructions