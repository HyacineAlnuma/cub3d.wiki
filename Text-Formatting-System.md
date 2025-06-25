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

**Example:**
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

Code | Couleur | Exemple d’usage
-- | -- | --
a | $${\color{black}BLACK}$$ | »a«Texte noir
b | $${\color{white}WHITE}$$ | »b«Texte blanc
c | $${\color{red}RED}$$ | »c«Texte rouge
d | $${\color{green}GREEN}$$ | »d«Texte vert
e | $${\color{blue}BLUE}$$ | »e«Texte bleu
f | $${\color{yellow}YELLOW}$$| »f«Texte jaune
g | $${\color{cyan}CYAN}$$ | »g«Texte cyan
h | $${\color{magenta}MAGENTA}$$ | »h«Texte magenta
i | $${\color{orange}ORANGE}$$ | »i«Texte orange
j | $${\color{purple}PURPLE}$$ | »j«Texte violet
k | $${\color{pink}PINK}$$ | »k«Texte rose
l | $${\color{brown}BROWN}$$ | »l«Texte marron
m | $${\color{gray}GRAY}$$ | »m«Texte gris
n | $${\color{lightgray}LIGHT GRAY}$$ | »n«Texte gris clair
o | $${\color{darkgray}DARK GRAY}$$ | »o«Texte gris foncé
p | $${\color{navy}NAVY}$$ | »p«Texte marine
q | $${\color{olive}OLIVE}$$ | »q«Texte olive
r | $${\color{lime}LIME}$$ | »r«Texte lime
s | $${\color{teal}TEAL}$$ | »s«Texte bleu-vert
t | $${\color{aqua}AQUA}$$ | »t«Texte aqua
u | $${\color{maroon}MAROON}$$ | »u«Texte bordeaux
v | $${\color{silver}SILVER}$$ | »v«Texte argenté
w | $${\color{gold}GOLD}$$ | »w«Texte doré
x | $${\color{coral}CORAL}$$ | »x«Texte corail
y | $${\color{salmon}SALMON}$$ | »y«Texte saumon
z | $${\color{chocolate}CHOCOLATE}$$ | »z«Texte chocolat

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
