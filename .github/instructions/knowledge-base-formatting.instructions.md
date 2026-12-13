---
name: knowledge-base-formatting
description: "Use when: formatting or editing documentation in the knowledge_base to ensure consistent markdown structure with proper spacing, code block formatting, and section organization"
applyTo: "**/*.md"
---

# Knowledge Base Formatting Guide

This instruction ensures consistent formatting across all documentation files in the knowledge_base repository.

## Horizontal Line Separators

- Place a horizontal line (`---`) **before each top-level heading (#)**
- Add three blank lines before the separator and one blank line after it

**Format:**
```
[blank line]
[blank line]
[blank line]
---
[blank line]
# Heading Title
```

## Code Blocks

Code blocks must follow this structure:
- Use ````bash` for shell/command examples
- Each code block starts with comment-based descriptions
- Each command or command group has a descriptive comment in the format: `# Action Description`
- Close with ````

**Format:**
```
````bash
# List installed packages
command-here

# Install package
command-here

# Remove package
command-here
````
```

## Section Spacing

- One blank line between H1 and H2 headings
- One blank line between H2 headings
- One blank line before code blocks
- One blank line after code blocks
- One blank line between code blocks and next section

## Heading Hierarchy

- Use `#` for main sections (Operating Systems, Categories)
- Use `##` for subsections (Package Managers, Tools)
- Use `###` only for sub-subsections if needed

## Content Guidelines

- Add `title` Frontmatter to each file with the kebab-case file name as human readable title
  - For example the file linux-kernel.md:
  ```markdown
  ---
  title: Linux Kernel
  ---
  ```
- Keep descriptions clear and concise
- Use inline code (backticks) for command names, flags, and file formats
- Use bold (**text**) for emphasis on important concepts
- Use block quotes (>) for additional context or notes

## Example Structure

```markdown
---

# Main Topic

Description of the main topic.



---

# Another Main Topic

## Subtopic

Description of the subtopic.

````bash
# Description of the command
command-name flags

# Another description
another-command flags
````

More content here.



---

# Next Topic
```

## Quick Checklist

When adding or updating documentation:
- ✓ Use `---` separator before each H1 heading
- ✓ Ensure proper blank line spacing
- ✓ Add comment descriptions to all code blocks
- ✓ Use consistent markdown formatting
- ✓ Keep command examples with descriptive comments
