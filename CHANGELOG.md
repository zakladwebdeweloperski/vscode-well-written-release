# Change Log

## [2.4.1] - 2026-01-07

### Added
- **Character Alias Field**: Added dedicated alias field to character cards
  - Located after surname in the same row as name
  - Validated like tags: only letters, digits, and underscores allowed
  - Automatically converted to uppercase for consistency
  - Used in folder naming structure (`name-surname-alias-hash`)
  - Previously folder naming used first nickname; now uses dedicated alias field
  - **Duplicate prevention**: Aliases must be unique across all characters

- **@ALIAS Title Parsing**: Automatically attach characters to Events and Fragments by typing aliases
  - Type `@ALIAS` in event or fragment titles (e.g., "Meeting with @DOC and @SHERLOCK")
  - Characters are automatically attached when pressing Enter or on blur
  - Works alongside existing `#TAG` syntax for tags
  - Alias map stored in `.well-written/aliases.json` for fast lookups

### Fixed
- **Character Creation Duplicate Prevention**: Form now switches to edit mode after first save
  - After creating a character, form automatically receives the character ID
  - Subsequent saves update the existing character instead of creating duplicates
  - Save button temporarily disabled during save operation to prevent rapid clicks

## [2.4.0] - 2026-01-02

### Added
- **Customizable Keyboard Shortcuts**: All panel-specific shortcuts are now exposed as VS Code commands
  - Users can customize shortcuts via File → Preferences → Keyboard Shortcuts
  - Search for "Well Written" to see all available commands
  - Events panel: Navigate Previous/Next (`Alt+Up`/`Alt+Down`), Delete Focused (`Alt+Delete`)
  - Outline panel: Navigate Previous/Next (`Alt+Up`/`Alt+Down`), Delete Focused (`Alt+Delete`)
- **Ctrl+Click Fold/Unfold All**: Click fold/unfold buttons while holding Ctrl to fold/unfold all items
  - Works on events, chapters, fragments, and month sections
  - Respects current state: if item is expanded, folds all; if collapsed, unfolds all

### Changed
- **View Options Styling**: Unified options card styling between Events and Outline panels
  - Moved common `.view-options` styles to shared CSS
  - Consistent horizontal layout with proper spacing
- **Delete Confirmation Focus**: When delete confirmation modal appears, the confirm button is now focused
  - Allows immediate confirmation with Enter key
  - Applies to both Events and Outline panels
- **Keyboard Shortcut Simplification**: Removed `Alt+Backspace` as delete shortcut
  - Conflicted with browser's undo functionality in webviews
  - Only `Alt+Delete` is now used for deletion

### Fixed
- **Alt+Delete Now Works**: Fixed keyboard deletion not working when input had content
  - Previously blocked deletion if input field contained text
  - Now correctly triggers delete confirmation regardless of input state
- **Month Section Fold/Unfold**: Fixed Ctrl+Click not working on month sections in Events
  - Backend was using wrong property name (`date` instead of `datetime`)
  - Fixed month key extraction logic to match frontend grouping

## [2.3.0] - 2025-12-29

### Added
- **Title Tag Extraction**: Events and Outline now automatically extract tags from title inputs
  - Type tags directly in event/fragment titles using `#tagname` syntax
  - Tags automatically extracted and added when pressing Enter or on blur (focus lost)
  - Tags are validated with the same rules as manual tag input (letters, digits, underscore only)
  - Case-insensitive duplicate checking prevents adding the same tag twice
  - New tags automatically converted to uppercase for consistency
  - Works seamlessly with existing meta search tag creation
  - Provides faster workflow for adding tags while creating event/fragment titles

### Changed
- **Tag Normalization**: All tag creation now uses consistent case-insensitive handling
  - New tags are automatically converted to uppercase
  - Duplicate checking is case-insensitive (TAG, tag, Tag are treated as same)
  - Applies to both manual tag input and title extraction
  - Ensures tag consistency across the entire application

## [2.2.2] - 2025-12-29

### Added
- **Character Cards - Textarea Auto-Resize**: All textareas now automatically resize to fit content
  - Universal feature that works in all webviews (Character, Events, Outline)
  - Textareas expand automatically as you type, no manual adjustment needed
  - Applied on load to show all existing content without scrollbars
  - Added `overflow-y: hidden` and `min-height: 2.5em` to textarea styles
  - Provides cleaner, more user-friendly form experience

### Changed
- **Character Cards - Section Collapsing**: Physical & Additional Info sections now collapsed by default on load
  - Only Basic Information section is expanded when opening a character card
  - Reduces initial visual clutter for cleaner interface
  - Users can expand sections as needed
- **Character Cards - Tags Layout**: Improved tags input and display
  - Tags input field now appears above the chips display (was below)
  - Added spacing (0.5em margin-top) between input and chips for better visual separation
  - Tags section no longer has unnecessary label above input
- **Meta Search Input Styling**: Unified input styling across all webviews
  - Removed custom `.meta-search-input` class in favor of standard `.input .input--field` classes
  - All meta search inputs (Character, Events, Outline) now use consistent common styles
  - Removed duplicate CSS from character, events, and outline specific styles
  - Smaller bundle sizes due to style consolidation

### Fixed
- **Common Styles - Section Padding**: Removed redundant top padding from `.section-content`
  - Changed from `padding: 1em` to `padding: 0 1em 1em 1em` (no top padding)
  - Section headers already have margin-bottom, so top padding was creating excessive spacing
  - More compact and visually balanced section layout

### Improved
- **Code Organization**: Better separation of concerns with common styles properly utilized
  - Meta search wrapper and input styles moved to common styles
  - All webviews benefit from unified styling approach
  - Easier maintenance with single source of truth for shared components

## [2.2.1] - 2025-12-24

### Added
- **UI Test**: Added test for Events suggestions isolation to ensure tag/character suggestions only appear for the focused input.

### Fixed
- **Tags Database**: Fixed `openTags` command registration and added automatic data refresh when the Tags Database view is loaded.

## [2.1.1] - 2025-12-22

### Added
- **E2E UI Tests**: Set up end-to-end UI testing infrastructure using `vscode-extension-tester`
  - Added `test-ui` script to `package.json`
  - Created basic UI smoke test to verify extension activation and sidebar visibility
- **Events System Tests**: New comprehensive test suite for the Events system
  - Tests for `EventManager` (CRUD, filtering, sorting)
  - Tests for `EventsWebviewPanel` message passing and character search logic
- **Testing Policy**: Established a rule to always create tests for new features and bug fixes

### Fixed
- **Package Configuration**: Added missing `repository` field to `package.json` to support extension packaging
- **Events Webview Bug**: Fixed an issue where character search results were displayed in all event inputs simultaneously
- **Events Webview Syntax Error**: Fixed a critical syntax error in `eventsWebviewPanel.js` that caused the webview script to fail

## [2.1.0] - 2025-10-26

### Added
- **Tags Database**: Centralized tag management system
  - Stores all tags in `.well-written/tags.json`
  - Automatically syncs tags from Characters, Events, and Outline
  - Provides autocomplete suggestions when adding tags in any view
  - `Tag Manager` command to view and manage all tags
  - `Scan Workspace for Tags` command to populate database from existing files

## [2.0.1] - 2025-10-25

### Added
- **Label Color Field**: New color picker in character cards
  - Allows assigning a custom color to each character
  - Located next to Character Type field
  - Useful for color-coding character types or groups
- **Shared CSS Architecture**: Centralized webview styles in `webViewStyles.js`
  - All webviews (Characters, Compilations, Events, Outline) now share common CSS variables
  - Ensures consistent theming across all panels
- **Textarea Auto-Resize**: "↕ Fit to Content" button for textareas in character cards
  - Automatically adjusts textarea height to fit content
  - Eliminates scrollbars for better visibility
  - Available for Description, Appearance, and Personality Traits fields
- **Remove Field from Defaults**: 🗑️ trash icon button to remove custom fields from defaults
  - Removes field from both project and global defaults with one click
  - Confirmation dialog to prevent accidental deletion
  - Located next to 💾 and 🌍 save buttons
- **Word Wrap Configuration Guide**: Added documentation for configuring word wrap in .wrt files
  - Users can now set custom word wrap column widths
  - Explained why .wrt files behave differently than Markdown files

### Changed
- **Tags Row Display**: Tags row in Events and Outline panels now hidden when empty
  - Only displays when character/event has tags assigned
  - Cleaner UI with less visual clutter
- **Marketplace Categories**: Updated for better discoverability
  - Added: Programming Languages, Formatters, Linters, Snippets
  - Extension now appears in more relevant search results
- **Word Wrap Defaults**: Removed forced word wrap from .wrt file defaults
  - Users now have full control over word wrap settings
  - Respects user's global and language-specific configurations

### Improved
- **Character Card Dirty Tracking**: Form now shows unsaved indicator for all changes
  - Nickname add/remove now triggers dirty state
  - Tag add/remove now triggers dirty state
  - Custom field add/remove now triggers dirty state
  - Label color changes trigger dirty state
- **Character Card UI**: Reduced spacing between sections for more compact layout
  - Section headers now have 10px bottom margin (was 15px)
- **Portrait Buttons**: Fixed alignment of Select/Remove buttons
  - Both buttons now have equal height and width
  - Removed unwanted margin from Select button
- **Folding Support**: Added `editor.foldingStrategy` to .wrt language defaults
  - Better folding/collapse behavior consistency with other file types

### Fixed
- **Event Linking Bug**: Fixed critical bug where linking events to outline fragments didn't save
  - eventId was being cleared before it could be used
  - Now properly saves fragment-event associations
- **Events Panel JavaScript Error**: Fixed "toggleEventExpand is not defined" error
  - Duplicate code line was breaking script parsing
  - Events panel now expands/collapses correctly
- **Button Styling**: Fixed .btn-add margin causing layout issues
  - Created .btn-add.with-margin class for buttons that need spacing
  - Portrait image buttons now properly aligned

## [2.0.0] - 2025-10-25

### ⚠️ BREAKING CHANGES
- **Character Storage Structure Changed**: Characters now stored in folders instead of flat JSON files
  - Old format: `.well-written/characters/name.json`
  - New format: `.well-written/characters/name-surname-alias-hash/character.json`
  - Images now stored within character folders (portrait.jpg, portrait.png, etc.)
  - **Migration required**: Use the command "Well Written: Migrate Characters to v2.0.0" from command palette
  - Backup your data before migrating!

### Added
- **Folder-based Character Storage**: Each character has its own folder with `character.json` and portrait image
- **Gender Select Dropdown**: Choose Male/Female/Other instead of free-text input
- **Migration Tool**: Automated migration command to convert v1.x characters to v2.0.0 structure
  - Preserves all character data
  - Moves images to character folders
  - Generates unique folder IDs with hash suffix
- **Character Schema v2.0**: Updated version field and folder-based ID system

### Changed
- Character folder naming: `name-surname-alias-hash` format for uniqueness
- Image handling: Portraits stored in character folders, not global images directory
- Image path storage: Relative to character folder, not workspace root

### Improved
- Better character isolation: Each character's data and media in own folder
- Reduced namespace conflicts: Hash suffix ensures unique folder names
- Cleaner workspace structure: No shared images directory

## [1.6.0] - 2025-10-25

### Added
- **Modular Architecture**: Refactored 3,300+ line monolithic `extension.js` into clean, maintainable modular structure
  - Each feature now in its own module under `src/features/`
  - Improved code organization and maintainability
  - Easier testing and development
- **Custom Field Definitions System**: Save and reuse custom character field templates
  - Save custom fields as Project Defaults (💾 button) - stored in `.well-written/field-definitions.json`
  - Save custom fields as Global Defaults (🌍 button) - stored in VS Code settings
  - Auto-merge system: local definitions override global definitions
  - Support for 6 field types: text, textarea, select, number, date, boolean
  - Configuration: `wellWritten.characterCard.defaultFields` in settings
- **FieldDefinitionsManager**: New module for managing custom field definitions
  - Load from global VS Code settings
  - Load from local project file
  - Merge with local precedence
  - Save to both locations

### Changed
- **Package Structure**: Main entry point moved from `./extension.js` to `./src/extension.js`
- **Character Card UI**: Added field definition management buttons to Custom Properties section
- **ESLint Configuration**: Updated to ignore old monolithic extension.js file

### Technical
- Created `src/` directory with feature-based subdirectories
- Extracted classes into separate modules:
  - `features/repetition/repetitionHighlighter.js`
  - `features/scene-markers/sceneMarkerProvider.js`
  - `features/word-counter/wordCounter.js`
  - `features/goal-counter/goalCounter.js`
  - `features/comments/commentHandler.js`
  - `features/characters/*` (4 modules including FieldDefinitionsManager)
  - `features/compilation/*` (3 modules)
- Updated `.vscodeignore` to exclude old files and scripts
- All 53 tests passing
  
## [1.5.1] - 2025-12-07

### Added
- **Inline Formatting in Compilation**: Rich text formatting support for DOCX export
	- `*italic*` - Italic text
	- `**bold**` - Bold text
	- `***bolditalic***` - Bold and italic text
	- `\*` - Escaped asterisk renders as literal `*` character
	- Mixed formatting support in single paragraph
	- Automatic parsing during DOCX compilation

## [1.5.0] - 2025-10-21

### Added
- **Compilation System**: Combine multiple draft files into publishable manuscripts
	- Sidebar view with compilations section
	- Configuration management with customizable settings
	- Auto-detection of all `.wrt` files in workspace
	- Manual file ordering with up/down buttons
	- Compilation options: strip scene markers, remove comments, optional title page
	- Metadata support: book title and author
	- Export formats: Markdown (`.md`) and DOCX (`.docx`)
	- Native DOCX generation using `docx` npm package
	- Professional manuscript formatting with proper headings
	- Optional title page with centered title and author
	- Horizontal rule support (`---`, `***`, `___`)
	- Quick compile from tree view context menu
	- Storage in `.well-written/compilations/` folder
- **Character Cards**: Comprehensive character management system
	- Multiple character cards open simultaneously in separate tabs
	- Full character database with extensive fields:
		- Basic information: name, surname, nicknames (multiple), age, gender, occupation, character type
		- Physical & personality: appearance description, personality traits, general description
		- Image support: attach character portraits with file picker and preview
		- Tag system: add tags for quick reference in drafts (e.g., `#watson`, `#detective`)
		- Custom properties: unlimited custom fields for story-specific details
	- Tree view in sidebar with icons for each character type (main, secondary, background, other)
	- Webview form UI organized into sections
	- Tag search: "Find Character Tags in Drafts" command to locate character mentions
	- JSON storage in `.well-written/characters/` folder
	- Images stored in `.well-written/images/` folder
- **Goal Counter**: Session-based writing goal tracker with timer
	- Click status bar to start/stop writing session
	- Real-time progress display: `0/500 words | 00:00`
	- Tracks words written during session
	- Goal celebration notification with writing speed stats
	- Setting: `wellWritten.goalCounter.dailyGoal` (default: 500 words)
- **Markdown Header Support**: Standard markdown headers (#, ##, ###, ####) in .wrt files
	- Bold and colored styling (distinct theme color like syntax highlighting)
	- Folding support - collapse/expand sections
	- Included in word count and compilation output
	- Converted to proper heading levels (H1-H4) in DOCX export

### Changed
- Enhanced sidebar organization with separate sections for characters and compilations
- Character list display shows full name (name + surname)
- Disabled line numbers in `.wrt` files for cleaner writing experience

### Fixed
- Compilation no longer leaves empty lines after removing scene markers and comments
- DOCX export now properly handles all heading levels (H1-H4)

### Dependencies
- Added `docx` (v9.5.1) for native Microsoft Word document generation

## [1.2.0] - 2025-10-14

### Added
- **Comments**: Add notes within your draft that won't affect word count or repetition analysis
	- Single-line comments with `//` syntax
	- Multi-line comments with `/* */` syntax
	- Escape comments with backslash: `\//` or `\/* */` to show literal text
	- Gray styling (theme-aware) with italic font
	- Automatically excluded from word count
	- Automatically excluded from repetition mode
	- Setting: `wellWritten.comments.color` to customize comment color

## [1.1.0] - 2025-10-14

### Added
- **Word Count**: Real-time word count display in status bar
	- Shows word count for `.wrt`, `.md`, and `.txt` files (configurable)
	- Hover tooltip displays detailed statistics (characters, words, pages)
	- Markdown-formatted tooltip with rich formatting
	- Automatically excludes scene markers from count
	- Configurable words per page (default: 250)
	- Option to include/exclude single-letter words (default: exclude)
	- Settings: `wellWritten.wordCount.enabledFileTypes`, `wellWritten.wordCount.wordsPerPage`, `wellWritten.wordCount.countSingleLetters`

## [1.0.0] - 2025-10-10

### Added
- **`.wrt` Language Support**: Custom file format for novel drafts with syntax highlighting
- **Customizable Colors**: User settings for scene markers and repetition mode colors
	- `wellWritten.sceneMarkers.color`: Customize scene marker color
	- `wellWritten.repetitionMode.colors`: Customize repetition highlighting colors
	- Real-time updates when settings change
- **Scene Markers**: Hierarchical organization system for drafts
	- `$` for scenes, `$$` for chapters, `$$$` for parts
	- Must be at start of line
	- Support for empty markers (to be filled later)
	- Scene markers excluded from compilation and word count
	- Visual styling with theme-aware colors and bold text
	- Folding support (like Markdown headings)
	- Outline view integration with hierarchical structure
	- Breadcrumbs navigation support
- **Repetition Mode**: Highlight repeated words in draft files
	- Toggle with `Ctrl+Alt+R` (Mac: `Cmd+Alt+R`)
	- Case-insensitive word matching (Test, test, TEST are same)
	- Support for apostrophes in contractions (don't, can't, won't)
	- Full support for Polish diacritics (ąćęłńóśźż)
	- Each repeated word gets unique color
	- Real-time updates as you type
	- Color-coded highlighting for easy identification
- **Language Configuration**: Auto-closing pairs, brackets, and word patterns for `.wrt` files
- **Default Editor Settings**: Word wrap and line numbers enabled by default for `.wrt` files
- **Comprehensive Testing**: 25+ test cases covering all features
- **Documentation**: Complete guides for scene markers and testing

### Technical Details
- Theme-aware color system for compatibility with light and dark themes
- Efficient decoration system for real-time updates
- Folding range provider for scene-based navigation
- Document symbol provider for outline view
- Regex pattern supporting Unicode characters (Polish, English)

### Notes
This is the initial release of Well Written, providing essential tools for novel writers to organize and edit their manuscripts in VS Code.