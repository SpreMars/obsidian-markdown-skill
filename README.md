# Obsidian Markdown Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Trae IDE](https://img.shields.io/badge/Trae%20IDE-Compatible-blue)](https://trae.ai)
[![Obsidian](https://img.shields.io/badge/Obsidian-Compatible-purple)](https://obsidian.md)

Create and edit valid Obsidian Flavored Markdown with wikilinks, embeds, callouts, properties, and other Obsidian-specific syntax.

## 🎯 Overview

Obsidian extends CommonMark and GFM with wikilinks, embeds, callouts, properties, comments, and other syntax. This skill covers only Obsidian-specific extensions -- standard Markdown (headings, bold, italic, lists, quotes, code blocks, tables) is assumed knowledge.

## 🚀 Quick Start

### Installation

#### Option 1: Clone to Trae Skills Directory
```bash
cd ~/.trae/skills/
git clone https://github.com/YOUR_USERNAME/obsidian-markdown-skill.git obsidian-markdown
```

#### Option 2: Clone to Project-Level Skills
```bash
cd your-project/.trae/skills/
git clone https://github.com/YOUR_USERNAME/obsidian-markdown-skill.git obsidian-markdown
```

### Usage

Once installed, the skill will be automatically available in Trae IDE when working with `.md` files in Obsidian, or when you mention wikilinks, callouts, frontmatter, tags, embeds, or Obsidian notes.

## 📝 Workflow: Creating an Obsidian Note

1. **Add frontmatter** with properties (title, tags, aliases) at the top of the file
2. **Write content** using standard Markdown for structure, plus Obsidian-specific syntax
3. **Link related notes** using wikilinks (`[[Note]]`) for internal vault connections
4. **Embed content** from other notes, images, or PDFs using the `![[embed]]` syntax
5. **Add callouts** for highlighted information using `> [!type]` syntax
6. **Verify** the note renders correctly in Obsidian's reading view

> **Tip**: Use `[[wikilinks]]` for notes within the vault (Obsidian tracks renames automatically) and `[text](url)` for external URLs only.

## 🔗 Internal Links (Wikilinks)

```markdown
[[Note Name]]                          Link to note
[[Note Name|Display Text]]             Custom display text
[[Note Name#Heading]]                  Link to heading
[[Note Name#^block-id]]                Link to block
[[#Heading in same note]]              Same-note heading link
```

### Block IDs

Define a block ID by appending `^block-id` to any paragraph:

```markdown
This paragraph can be linked to. ^my-block-id
```

For lists and quotes, place the block ID on a separate line after the block:

```markdown
> A quote block

^quote-id
```

## 📎 Embeds

Prefix any wikilink with `!` to embed its content inline:

```markdown
![[Note Name]]                         Embed full note
![[Note Name#Heading]]                 Embed section
![[image.png]]                         Embed image
![[image.png|300]]                     Embed image with width
![[document.pdf#page=3]]               Embed PDF page
```

### Embed Types

| Type | Syntax | Example |
|------|--------|---------|
| Note | `![[Note Name]]` | `![[Project Plan]]` |
| Section | `![[Note#Heading]]` | `![[API Docs#Authentication]]` |
| Image | `![[image.png]]` | `![[screenshot.png\|600]]` |
| PDF | `![[doc.pdf#page=N]]` | `![[manual.pdf#page=5]]` |
| Audio | `![[audio.mp3]]` | `![[recording.mp3]]` |
| Video | `![[video.mp4]]` | `![[demo.mp4]]` |

See [references/EMBEDS.md](references/EMBEDS.md) for more embed types.

## 💬 Callouts

```markdown
> [!note]
> Basic callout.

> [!warning] Custom Title
> Callout with a custom title.

> [!faq]- Collapsed by default
> Foldable callout (- collapsed, + expanded).
```

### Available Callout Types

| Type | Use Case |
|------|----------|
| `note` | General notes |
| `tip` | Helpful tips |
| `warning` | Warnings |
| `important` | Important information |
| `info` | Informational |
| `example` | Examples |
| `quote` | Quotations |
| `bug` | Bug reports |
| `danger` | Critical dangers |
| `success` | Success messages |
| `failure` | Failure messages |
| `question` | Questions |
| `abstract` | Summaries |
| `todo` | Todo items |

See [references/CALLOUTS.md](references/CALLOUTS.md) for the full list with aliases, nesting, and custom CSS callouts.

## 📋 Properties (Frontmatter)

```yaml
---
title: My Note
date: 2024-01-15
tags:
  - project
  - active
aliases:
  - Alternative Name
cssclasses:
  - custom-class
---
```

### Default Properties

| Property | Purpose |
|----------|---------|
| `tags` | Searchable labels |
| `aliases` | Alternative note names for link suggestions |
| `cssclasses` | CSS classes for styling |

See [references/PROPERTIES.md](references/PROPERTIES.md) for all property types, tag syntax rules, and advanced usage.

## 🏷️ Tags

```markdown
#tag                    Inline tag
#nested/tag             Nested tag with hierarchy
```

**Tag Rules**:
- Can contain letters, numbers (not first character), underscores, hyphens, and forward slashes
- Can also be defined in frontmatter under the `tags` property

## 💭 Comments

```markdown
This is visible %%but this is hidden%% text.

%%
This entire block is hidden in reading view.
%%
```

## ✨ Obsidian-Specific Formatting

```markdown
==Highlighted text==                   Highlight syntax
```

## 📐 Math (LaTeX)

```markdown
Inline: $e^{i\pi} + 1 = 0$

Block:
$$
\frac{a}{b} = c
$$
```

## 📊 Diagrams (Mermaid)

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Do this]
    B -->|No| D[Do that]
```
````

### Linking Mermaid Nodes to Obsidian Notes

Add `class NodeName internal-link;` to make nodes clickable:

```mermaid
graph TD
    A[Start] --> B[Project Plan]
    class B internal-link;
```

## 📝 Footnotes

```markdown
Text with a footnote[^1].

[^1]: Footnote content.

Inline footnote.^[This is inline.]
```

## 📄 Complete Example

````markdown
---
title: Project Alpha
date: 2024-01-15
tags:
  - project
  - active
status: in-progress
---

# Project Alpha

This project aims to [[improve workflow]] using modern techniques.

> [!important] Key Deadline
> The first milestone is due on ==January 30th==.

## Tasks

- [x] Initial planning
- [ ] Development phase
  - [ ] Backend implementation
  - [ ] Frontend design

## Notes

The algorithm uses $O(n \log n)$ sorting. See [[Algorithm Notes#Sorting]] for details.

![[Architecture Diagram.png|600]]

Reviewed in [[Meeting Notes 2024-01-10#Decisions]].
````

## 📁 File Structure

```
obsidian-markdown/
├── README.md              # This file
├── SKILL.md               # Skill definition
└── references/
    ├── CALLOUTS.md        # Complete callout reference
    ├── EMBEDS.md          # Embed types and syntax
    └── PROPERTIES.md      # Property types and rules
```

## ✅ Best Practices

1. **Use wikilinks for internal references**
   - `[[Note Name]]` for notes within the vault
   - `[text](url)` for external URLs only

2. **Add frontmatter to all notes**
   - Include `title`, `date`, and `tags`
   - Use `aliases` for alternative names

3. **Use callouts for important information**
   - `> [!warning]` for critical warnings
   - `> [!tip]` for helpful tips
   - `> [!important]` for key information

4. **Embed related content**
   - Use `![[image.png]]` for images
   - Use `![[Note#Section]]` for note sections

5. **Organize with tags**
   - Use nested tags: `#project/active`
   - Add tags to frontmatter for consistency

## 🔗 Related Skills

- **superpowers** - For TDD, systematic debugging, code review workflows
- **product-manager** - For PRD writing with Obsidian integration
- **fullstack-developer** - For code formatting and linting

## 📚 References

- [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown)
- [Internal links](https://help.obsidian.md/links)
- [Embed files](https://help.obsidian.md/embeds)
- [Callouts](https://help.obsidian.md/callouts)
- [Properties](https://help.obsidian.md/properties)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Made with ❤️ for Obsidian users who care about note quality**
