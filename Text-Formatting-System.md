# Text Formatting System

## Overview

This text formatting system provides a printf-like directive syntax for rendering styled text with custom fonts, colors, and formatting options. The system uses special directive markers to control text appearance and behavior within the `draw_text` function.

## Function Signature

```c
void draw_text(wchar_t *glyphs, t_text_properties prop, t_img_data *img);
```

## Directive Syntax

Directives are enclosed between `»` (start marker) and `«` (end marker). The general format is:

```
»directive«text content
```

**Example:**
```
»3u«Hello »h«world, »y«My »t«name »s1«is cub3d»4« this »b«is my glyph »a«f»b«e»c«a»d«t«e»u«f«r»g«e»h«! Amazing »9v«☻
```

## Directive Categories

### Font Size Directives (1-9)

Control the font size of the text. Numbers 1-9 represent different font sizes, where:
- `1` = Smallest font size
- `9` = Largest font size

**Syntax:** `»[1-9]«`

**Examples:**
- `»1«Small text`
- `»4«Medium text`
- `»9«Large text`
- `»4«H»3«ello, world` (Mixed font sizes)

### Color Directives (a-z)

Lowercase letters from `a` to `z` represent predefined colors defined in `glyphs.h`.

**Syntax:** `»[a-z]«`

**Color Examples:**
- `»a«` = WHITE (BLANC)
- `»c«` = RED (ROUGE)
- `»b«` = [Color defined in glyphs.h]
- `»h«` = [Color defined in glyphs.h]
- `»y«` = [Color defined in glyphs.h]

**Usage Examples:**
- `»a«White text`
- `»c«Red text`
- `»a«f»b«e»c«a»d«t«e»u«f«r»g«e»h«` (Rainbow effect)

### Special Formatting Directives

#### Uppercase Modifier (`u`)
Forces the following text to be rendered in uppercase.

**Syntax:** `»u«` or combined with font size `»[1-9]u«`

**Examples:**
- `»u«hello` → renders as "HELLO"
- `»3u«Hello` → renders as "HELLO" in font size 3

#### True Break Modifier (`#`)
Activates true break mode, which forces line breaks based on the character count defined in `t_text_properties`, regardless of word boundaries.

**Syntax:** `»#«`

**Behavior:**
- **Normal mode:** Line breaks occur only at `\n` characters or after complete words
- **True break mode:** Line breaks occur at the specified character count, even in the middle of words

### Special Characters

The system supports special characters and Unicode symbols:
- `»9v«☻` = Smiley face in large font

## Usage Examples

### Basic Text with Mixed Formatting
```c
wchar_t text[] = L"»3u«Hello »h«world, »y«My »t«name »s1«is cub3d»4«!";
draw_text(text, properties, img_data);
```

### Colorful Text
```c
wchar_t text[] = L"»a«White »c«Red »b«Blue text";
draw_text(text, properties, img_data);
```

### Rainbow Effect
```c
wchar_t text[] = L"»a«R»b«A»c«I»d«N»e«B»f«O»g«W";
draw_text(text, properties, img_data);
```

### True Break Example
```c
wchar_t text[] = L"»#«This text will break at exact character count";
draw_text(text, properties, img_data);
```

## Implementation Notes

### Color Definitions
All color codes (a-z) must be defined in `glyphs.h` with their corresponding color values:
```c
// Example definitions in glyphs.h
#define COLOR_A 0xFFFFFF  // WHITE (BLANC)
#define COLOR_C 0xFF0000  // RED (ROUGE)
// ... other color definitions
```

### Text Properties Structure
The `t_text_properties` structure should contain:
- Character count limit for true break mode
- Default font size
- Default color
- Line spacing settings
- Other rendering parameters

### Performance Considerations
- Directive parsing occurs during text rendering
- Consider caching parsed directives for frequently used text
- Unicode support requires proper wchar_t handling

## Advanced Usage

### Combining Directives
Multiple directives can be combined for complex formatting:
```c
L"»3u«»a«TITLE»4«»b« - Subtitle»1«»c« (small red note)"
```

### Nested Formatting
Directives can be nested or sequenced for fine-grained control:
```c
L"»9«Big »5«medium »1«tiny»5« medium »9«big again"
```

## Error Handling

- Invalid directive characters are ignored
- Unclosed directives continue until the next valid directive
- Color codes not defined in glyphs.h may result in default color
- Font sizes outside 1-9 range are clamped to valid values

## Migration Guide

When upgrading from standard printf-style formatting:
1. Replace `%` with `»` and `«` markers
2. Convert format specifiers to directive codes
3. Update color definitions in glyphs.h
4. Test true break functionality with your text layout requirements