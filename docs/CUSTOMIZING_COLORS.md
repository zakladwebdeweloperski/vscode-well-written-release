# Customizing Colors

Well Written allows you to customize colors for both scene markers and repetition mode highlighting to match your personal preferences and theme.

## Scene Marker Color

### Default Behavior
By default, scene markers use your theme's line number color (`editorLineNumber.activeForeground`), which automatically adjusts based on whether you're using a light or dark theme.

### Custom Color
To set a custom color:

1. Open Settings: `Ctrl+,` (or `Cmd+,` on Mac)
2. Search for: `wellWritten.sceneMarkers.color`
3. Enter your preferred color

**Color Format Examples:**
- Hex: `#6495ED`
- RGB: `rgb(100, 149, 237)`
- RGBA (with transparency): `rgba(100, 149, 237, 0.8)`
- Named colors: `cornflowerblue`, `purple`, `darkgreen`

**Example settings.json:**
```json
{
  "wellWritten.sceneMarkers.color": "#6495ED"
}
```

### Recommendations
- **Light themes**: Darker colors work best (`#586E75`, `#268BD2`, `#2AA198`)
- **Dark themes**: Lighter colors work best (`#93A1A1`, `#6C71C4`, `#859900`)
- **Leave empty** for automatic theme-aware color (recommended)

## Repetition Mode Colors

### Default Colors
Repetition mode uses 8 semi-transparent colors that rotate:
1. Red: `rgba(255, 100, 100, 0.3)`
2. Blue: `rgba(100, 150, 255, 0.3)`
3. Green: `rgba(100, 255, 150, 0.3)`
4. Orange: `rgba(255, 200, 100, 0.3)`
5. Purple: `rgba(200, 100, 255, 0.3)`
6. Yellow: `rgba(255, 255, 100, 0.3)`
7. Cyan: `rgba(100, 255, 255, 0.3)`
8. Pink: `rgba(255, 150, 200, 0.3)`

### Custom Colors
To customize repetition colors:

1. Open Settings: `Ctrl+,`
2. Search for: `wellWritten.repetitionMode.colors`
3. Click "Edit in settings.json"
4. Modify the color array

**Example settings.json:**
```json
{
  "wellWritten.repetitionMode.colors": [
    "rgba(255, 100, 100, 0.3)",
    "rgba(100, 150, 255, 0.3)",
    "rgba(100, 255, 150, 0.3)",
    "rgba(255, 200, 100, 0.3)"
  ]
}
```

### Tips for Repetition Colors
- **Use RGBA with transparency** (0.2-0.4 alpha) so text remains readable
- **Provide at least 4-6 colors** for good variety
- **Test with both light and dark themes** if you switch themes
- **Colors rotate**: If you have 20 repeated words but only 5 colors, they cycle through

### Color Ideas by Theme

#### Solarized Light
```json
{
  "wellWritten.sceneMarkers.color": "#586E75",
  "wellWritten.repetitionMode.colors": [
    "rgba(220, 50, 47, 0.25)",
    "rgba(38, 139, 210, 0.25)",
    "rgba(133, 153, 0, 0.25)",
    "rgba(181, 137, 0, 0.25)",
    "rgba(203, 75, 22, 0.25)",
    "rgba(108, 113, 196, 0.25)"
  ]
}
```

#### Dark+
```json
{
  "wellWritten.sceneMarkers.color": "#858585",
  "wellWritten.repetitionMode.colors": [
    "rgba(255, 100, 100, 0.3)",
    "rgba(100, 150, 255, 0.3)",
    "rgba(100, 255, 150, 0.3)",
    "rgba(255, 200, 100, 0.3)"
  ]
}
```

#### Monokai
```json
{
  "wellWritten.sceneMarkers.color": "#F92672",
  "wellWritten.repetitionMode.colors": [
    "rgba(249, 38, 114, 0.25)",
    "rgba(102, 217, 239, 0.25)",
    "rgba(166, 226, 46, 0.25)",
    "rgba(253, 151, 31, 0.25)",
    "rgba(174, 129, 255, 0.25)"
  ]
}
```

## Testing Your Colors

1. Open a `.wrt` file with scene markers
2. Toggle repetition mode: `Ctrl+Alt+R`
3. Check that:
   - Scene markers are visible and readable
   - Repetition highlights don't obscure text
   - Colors work well with your theme
4. Switch themes to test compatibility

## Resetting to Defaults

To reset to default colors:
1. Open Settings: `Ctrl+,`
2. Search for the setting
3. Click the gear icon → "Reset Setting"

Or remove from settings.json:
```json
{
  // Remove these lines to reset:
  // "wellWritten.sceneMarkers.color": "",
  // "wellWritten.repetitionMode.colors": [...]
}
```

## Troubleshooting

### Colors don't update
- Make sure you saved the settings
- If in Extension Development Host, restart the debug session

### Can't see the highlights
- Increase opacity in RGBA (e.g., change `0.2` to `0.4`)
- Try a more contrasting color for your theme

### Too many/too few colors
- You can add or remove colors from the array
- Minimum recommended: 3-4 colors
- Maximum practical: 10-12 colors

### Scene markers not visible
- Try a more contrasting color
- Or leave empty to use automatic theme color
- Test in both light and dark themes
