# GitHub Markdown cheatsheet

## Embedded images

```markdown
![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png?raw=true)
```

![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png?raw=true)

---

## Links

```markdown
[Google](https://www.google.com)
```

[Google](https://www.google.com)

### Link to section in same page

```markdown
[Embedded images](#embedded-images)
```

[Embedded images](#embedded-images)

## Links to Wiki pages

Important: It does not matter whether Wiki pages are saved in subfolders.

### Short links

```markdown
[Home Page](Home)
```

[Home Page](Home)<br/>

**Working in GitHub but not in IntelliJ:**

```markdown
[[Home]]
[[Home Page|Home]]
```

### URL links

```markdown
[Home Page](https://github.com/smarkwal/jarhc/wiki/Home)
```

[Home Page](https://github.com/smarkwal/jarhc/wiki/Home)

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

Also works in lists:

* Item 1\
  Item 1, line 2
* Item 2  
  Item 2, line 2
* Item 3<br/>
  Item 3, line 2

---

## Tables

```markdown
| Left     | Center | Right |
|:---------|:------:|------:|
| `code`   | 230 KB |     1 |
| **bold** |  12 B  |     2 |
```

| Left     | Center | Right |
|:---------|:------:|------:|
| `code`   | 230 KB |     1 |
| **bold** |  12 B  |     2 |

---

## Collapsed sections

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

### Diagrams

````markdown
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```
````

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```
