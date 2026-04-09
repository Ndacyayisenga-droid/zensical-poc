---
icon: lucide/rocket
---

# Zensical POC Documentation

Welcome to the **Zensical Proof of Concept** documentation site. This POC demonstrates how Zensical satisfies common documentation requirements.

## Overview

This documentation is built with **Docs-as-Code** using Markdown. All content is version-controlled and built via CI/CD.

### Key Features Demonstrated

- **Docs-as-Code** — Markdown files in `docs/`
- **Syntax highlighting** — Code blocks with language-specific coloring
- **Line numbers** — Optional line numbering in code snippets
- **Copy button** — One-click copy for code blocks
- **Code annotations** — Clickable markers that reveal inline explanations
- **Search** — Built-in full-text search (use the search bar above)
- **Table of Contents** — Auto-generated TOC with linkable headers
- **Responsive design** — Works on mobile and desktop
- **Accessibility** — Semantic HTML, keyboard navigation, theme support
- **Content tabs** — Tabbed code blocks for multi-language examples
- **Admonitions** — Note, warning, tip, and collapsible blocks
- **Mermaid diagrams** — Sequence, class, and flowchart diagrams

## Quick Links

| Page | Description |
|------|-------------|
| [Getting Started](getting-started.md) | Installation and local development |
| [Code Examples](code-examples.md) | Java, YAML, Bash examples and Mermaid diagrams |
| [Accessibility](accessibility.md) | Accessibility configuration and tips |
| [Markdown in 5min](markdown.md) | Quick Markdown syntax reference |

## Architecture

The following diagram shows the documentation build pipeline:

``` mermaid
flowchart LR
    subgraph Source
        MD[Markdown Files]
        TOML[zensical.toml]
    end

    subgraph Build
        Zensical[Zensical Build]
    end

    subgraph Output
        HTML[Static HTML Site]
        Site[GitHub Pages]
    end

    MD --> Zensical
    TOML --> Zensical
    Zensical --> HTML
    HTML --> Site
```

## Feature Showcase

### Admonitions

!!! note

    This is a **note** admonition. Use it to provide helpful information.

!!! warning

    This is a **warning** admonition. Be careful!

### Collapsible Details

??? info "Click to expand for more info"

    This content is hidden until you click to expand it.
    Great for FAQs or long explanations.

### Code Annotations

``` python hl_lines="2" title="Code blocks"
def greet(name):
    print(f"Hello, {name}!") # (1)!

greet("Python")
```

1. Code annotations allow to attach notes to lines of code.
   See the [documentation](https://zensical.org/docs/authoring/code-blocks/#code-annotations).

Code can also be highlighted inline: `#!python print("Hello, Python!")`.

### Content Tabs

=== "Python"

    ``` python
    print("Hello from Python!")
    ```

=== "Rust"

    ``` rs
    println!("Hello from Rust!");
    ```

### Formatting

- ==This was marked (highlight)==
- ^^This was inserted (underline)^^
- ~~This was deleted (strikethrough)~~
- H~2~O
- A^T^A
- ++ctrl+alt+del++

### Task Lists

* [x] Install Zensical
* [x] Configure `zensical.toml`
* [x] Write amazing documentation
* [ ] Deploy anywhere

### Footnotes

Here's a sentence with a footnote.[^1]

Hover it, to see a tooltip.

[^1]: This is the footnote.

## Getting Help

- Internal link: [Code Examples — Java](code-examples.md#java-example)
- External link: [Zensical Documentation](https://zensical.org/docs/)
- Intentionally broken link (for testing dead link detection): [Broken Example](https://httpbin.org/status/404)
