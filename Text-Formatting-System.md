# Overview

This text formatting system provides a printf-like directive syntax for rendering styled text with custom fonts, colors, and formatting options. The system uses special directive markers to control text appearance and behavior within the `draw_text` function.

```c
void draw_text(wchar_t *glyphs, t_text_properties prop, t_img_data *img);
```

## Directive Syntax

Directives are enclosed between `»` (start marker) and `«` (end marker). The general format is:

```c
"»directive« Hi !"
```

*Example:*
```c
"»3u«Hello »h«world, »y«My »t«name »s1«is cub3d»4« this »b«is my glyph »a«f»b«e»c«a»d«t«e»u«f«r»g«e»h«! Amazing »9v«☻"
```

# Directive Categories

## 📏 Font Size Directives (1-9)
<table>
<thead>
<tr>
<th>Directive</th>
<th>Size</th>
<th>Example</th>
<th>Result</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>»1«</code></td>
<td>Smallest</td>
<td><code>»1«Tiny text</code></td>
<td><small>Tiny text</small></td>
</tr>
<tr>
<td><code>»4«</code></td>
<td>Medium</td>
<td><code>»4«Normal text</code></td>
<td>Normal text</td>
</tr>
<tr>
<td><code>»9«</code></td>
<td>Largest</td>
<td><code>»9«Big text</code></td>
<td><h2>Big text</h2></td>
</tr>
</tbody>
</table>

**Usage Examples:**
- `»9«C»7«apital letters are important`
- `»2«I'm scared.... »9«AHHHHHHHH`

<br>

## 🌈 Color Directives (a-z)

Lowercase letters from `a` to `z` represent predefined colors defined in `glyphs.h`.

**Syntax:** `»[a-z]«`

| Code | Color | Usage |
|------|-------|-------|
| `»a«` | <span style="color: white; background: black; padding: 2px 8px;">WHITE</span> | `»a«White text` |
| `»c«` | <span style="color: red; padding: 2px 8px;">RED</span> | `»c«Red text` |
| `»b«` | <span style="color: blue; padding: 2px 8px;">BLUE</span> | `»b«Blue text` |
| `»h«` | <span style="color: gray; padding: 2px 8px;">GRAY</span> | `»h«Gray text` |
| `»y«` | <span style="color: yellow; background: black; padding: 2px 8px;">YELLOW</span> | `»y«Yellow text` |

**Usage Examples:**
- `»a«TE»j«XT`
- `»c«Red text`
- `»a«f»b«e»c«a»d«t«e»u«f«r»g«e»h«` (Colorful effect)

<br>

## ✨ Special Formatting Directives

### True Break Modifier (`#`)
Activates true break mode, which forces line breaks based on the character count defined in `t_text_properties`, regardless of word boundaries.

**Syntax:** `»#«`

**Behavior:**
- **Normal mode:** Line breaks occur only at `\n` characters or after complete words
- **True break mode:** Line breaks occur at the specified character count, even in the middle of words

<br>

# Usage Examples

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

<br>

# Error Handling

- Invalid directive characters break the directive
- Unclosed directives will continue until it encounter an invalid directive
