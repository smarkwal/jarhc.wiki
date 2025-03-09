# GitHub Markdown cheatsheet

This is a cheatsheet for Markdown syntax which works in GitHub Wiki <u>and</u> IntelliJ Markdown preview.

## URLs to files in repository

**URL to GitHub Pages (files in `/docs`)**

`https://smarkwal.github.io/jarhc/...`

Example: https://smarkwal.github.io/jarhc/jarhc-logo.png

**URL to a file anywhere in the repository**

`https://github.com/smarkwal/jarhc/blob/master/...?raw=true`

Example: https://smarkwal.github.io/jarhc/jarhc-logo.png?raw=true

## Text

```markdown
**Bold**
*Italic*
<u>Underline</u>
~~Strikethrough~~
<sup>Superscript</sup>
<sub>Subscript</sub>
```

**Bold**<br/>
*Italic*<br/>
<u>Underline</u><br/>
~~Strikethrough~~<br/>
<sup>Superscript</sup><br/>
<sub>Subscript</sub>

## Image

```markdown
![JarHC Logo](https://smarkwal.github.io/jarhc/jarhc-logo.png)
```

![JarHC Logo](https://smarkwal.github.io/jarhc/jarhc-logo.png)

Resized image:

```markdown
<img src="https://smarkwal.github.io/jarhc/jarhc-logo.png" alt="JarHC Logo" width="150"/>
```

<img src="https://smarkwal.github.io/jarhc/jarhc-logo.png" alt="JarHC Logo" width="150"/>

---

## Quote

```markdown
> This is a quote.
```

> This is a quote.

Can also be used to create "alerts":

```markdown
> **Important**<br/>
> This is a note.
```

> **Important**<br/>
> This is a note.

---

## Link

```markdown
[Google](https://www.google.com)
```

[Google](https://www.google.com)

### Link to Wiki page

Important: It does not matter whether Wiki page is saved in a subdirectory.

```markdown
[Home Page](Home)
```

[Home Page](Home)<br/>

### Link to section in same page

```markdown
[Collapsed section](#collapsed-section)
```

[Collapsed section](#collapsed-section)

---

## Line breaks

* 2 spaces at end of line
* Backslash `\` at end of line
* `<br/>` tag at end of line

```makrdown
Line 1  
Line 2

Line 1\
Line 2

Line 1<br/>
Line 2
```

All three options also work in lists and quotes. `<br/>` also works in tables.

---

## Table

```markdown
| Left                      |          Center           |                     Right |
|:--------------------------|:-------------------------:|--------------------------:|
| `code`                    | 230 KB                    | 1                         |
| **bold**                  | 12 B                      | 2                         |
| This is a vert long text. | This is a vert long text. | This is a vert long text. |
```

| Left                      |          Center           |                     Right |
|:--------------------------|:-------------------------:|--------------------------:|
| `code`                    |          230 KB           |                         1 |
| **bold**                  |           12 B            |                         2 |
| This is a vert long text. | This is a vert long text. | This is a vert long text. |

---

## Collapsed section

```markdown
<details>
<summary>Text about collapsed section</summary>

Add any kind of content here.

</details>
```

<details>
<summary>Text about collapsed section</summary>

Add any kind of content here.

</details>

---

## Diagram

````markdown
```mermaid
graph TD
    A --> B
    A --> C
    B --> D
    C --> D
```
````

```mermaid
graph TD
    A --> B
    A --> C
    B --> D
    C --> D
```

[Mermaid Diagram Syntax](https://mermaid.js.org/intro/syntax-reference.html)
