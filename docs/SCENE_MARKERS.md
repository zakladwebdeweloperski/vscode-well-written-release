# Scene Markers Feature

## Overview
Scene markers provide visual organization and navigation for `.wrt` draft files. They allow authors to structure their stories with hierarchical divisions and navigate easily through the outline view.

## Syntax

### Three Levels of Markers
- `$` - Scene (smallest division)
- `$$` - Chapter (medium division)
- `$$$` - Part (largest division)

### Rules
1. **Must start at beginning of line** - no leading whitespace
2. **Case sensitive** - only `$` character recognized
3. **Empty markers allowed** - can be filled in later
4. **Not compiled** - excluded from final output
5. **Not counted** - excluded from word count

## Examples

```wrt
$$$ Part One - The Beginning

$$ Chapter 1 - Introduction

$ Scene 1 - The Arrival
Story content here...
Multiple paragraphs of text.

$ Scene 2 - The Meeting
More story content...

$ 
Empty scene marker (to be filled later)

$$ Chapter 2 - Development

$ Scene 3 - Rising Action
Content continues...
```

## Features

### Visual Styling
- **Bold text** for visibility
- **Theme-aware colors** - uses VS Code semantic colors
- **Subtle background** highlighting
- **Left border** for chapters and parts (thicker for parts)
- **Overview ruler marks** for quick navigation

### Folding
Scene markers create foldable regions, similar to Markdown headings:

**Expanded View:**
```wrt
▼ $ Scene 1 - The Arrival
  Story content here...
  Multiple paragraphs...
  
▼ $ Scene 2 - The Meeting
  More content...
```

**Collapsed View:**
```wrt
▶ $ Scene 1 - The Arrival ...
▶ $ Scene 2 - The Meeting ...
▶ $ Scene 3 - The Resolution ...
```

**How to Fold:**
- Click the arrow icon next to the scene marker
- Or use `Ctrl+Shift+[` to fold current section
- Or use `Ctrl+K Ctrl+0` to fold all

### Outline View
Scene markers appear in VS Code's outline view:

**Outline Panel:**
```
📑 Part One - The Beginning
  📚 Chapter 1 - Introduction
    🎬 Scene 1 - The Arrival
    🎬 Scene 2 - The Meeting
  📚 Chapter 2 - Development
    🎬 Scene 3 - Rising Action
```

**Access Outline:**
- View > Outline
- Or Explorer sidebar > Outline section
- Click any item to jump to that section

### Breadcrumbs
When enabled, breadcrumbs show your current location:

```
test-draft.wrt > Part One > Chapter 1 > Scene 1
```

## Theme Compatibility

Scene markers use semantic theme colors (`textPreformat.foreground`) which work well in:
- ✅ Light themes (e.g., Solarized Light, Light+)
- ✅ Dark themes (e.g., Dark+, Monokai, Dracula)
- ✅ High contrast themes

The styling adapts automatically to your current theme.

## Use Cases

### 1. Story Organization
```wrt
$$$ Act One
$$ Chapter 1
$ Opening Scene
$ Inciting Incident
$$ Chapter 2
$ Rising Tension
$ Plot Twist
```

### 2. Planning (Empty Markers)
```wrt
$$$ Part One
$$ Chapter 1
$
$
$
$$ Chapter 2
$
$
```

### 3. Complex Structure
```wrt
$$$ Book One - The Fellowship
$$ Prologue
$ The Shire
$ Gandalf's Warning
$$ Chapter 1 - A Long Expected Party
$ Bilbo's Birthday
$ The Ring's Power
```

### 4. Multi-POV Stories
```wrt
$$ Chapter 1
$ John's POV - Morning
$ Mary's POV - Morning
$$ Chapter 2
$ John's POV - Afternoon
$ Mary's POV - Afternoon
```

## Workflow Tips

### Quick Navigation
1. Use outline view to see story structure
2. Click scene markers to jump between sections
3. Use breadcrumbs to see current position
4. Fold completed sections to focus on current work

### Draft Planning
1. Start with empty markers to outline structure
2. Fill in scene titles as you plan
3. Write content under each marker
4. Reorganize by moving entire folded sections

### Review Process
1. Fold all scenes to see overview
2. Expand one scene at a time for focused review
3. Use outline to track progress through manuscript

## Technical Details

### Symbol Types in Outline
- `$$$` (Part) → Module symbol
- `$$` (Chapter) → Class symbol
- `$` (Scene) → Method symbol

### Folding Behavior
- Each marker creates a foldable region
- Region extends until next marker of same or higher level
- Hierarchical: folding a chapter folds all its scenes

### Performance
- Real-time updates as you type
- Efficient decoration system
- No impact on large files (tested with 10,000+ lines)

## Future Enhancements
- [ ] Scene statistics (word count per scene)
- [ ] Scene templates
- [ ] Rearrange scenes via drag-and-drop
- [ ] Export outline to separate file
- [ ] Scene notes/metadata
