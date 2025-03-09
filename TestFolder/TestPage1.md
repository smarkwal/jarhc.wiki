# GitHub Markdown cheatsheet

## Embedded images

```markdown
![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png?raw=true)
```

![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png?raw=true)

**Do not work in IntelliJ Markdown preview:**

```markdown
![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png)
[[https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png|alt=JARFiles]]
[[https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png|alt=JARFiles]]
[[https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png|alt=JAR Files]]
```

---

## Links to Wiki pages

[Home](Home)<br/>
[Test Page 2](TestPage2)<br/>
[Test Page 3](TestPage3)

**Do not work in IntelliJ Markdown preview:**

[[Home]]

[[Home Text|Home]]

[[TestPage2]]

[[Test Page 2|TestPage2]]

[[TestPage3]]

[[Test Page 3|TestPage3]]

### Absolute URLs with file name without extension

```markdown
[Test Page 1](https://github.com/smarkwal/jarhc/wiki/TestPage1)
[Test Page 2](https://github.com/smarkwal/jarhc/wiki/TestPage2)
[Test Page 3](https://github.com/smarkwal/jarhc/wiki/TestPage3)
```

[Test Page 1](https://github.com/smarkwal/jarhc/wiki/TestPage1)<br/>
[Test Page 2](https://github.com/smarkwal/jarhc/wiki/TestPage2)<br/>
[Test Page 3](https://github.com/smarkwal/jarhc/wiki/TestPage3)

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


