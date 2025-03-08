# Test Page 1

## Embedded images

### Current format

![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png?raw=true)

### Current format without `?raw=true`

![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png)

### Proposed format

[[https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png|alt=JARFiles]]

## Links

### Relative path to page in same folder

With file extension: **Create new page**

[Test Page 2](TestPage2.md)

Without file extension:

[Test Page 2](TestPage2)

### Relative path to page in parent folder

With file extension:

[Home](../Home.md) **Not found**

Without file extension:

[Home](../Home) **Not found**

### Relative path to page in subfolder

With file extension:

[Test Page 3](SubFolder/TestPage3.md) **Create new page**

Without file extension:

[Test Page 3](SubFolder/TestPage3) **Create new page**

### Absolute path to page in same folder

With file extension: **Not found**

[Test Page 2](/TestFolder/TestPage2.md)

Without file extension: **Not found**

[Test Page 2](/TestFolder/TestPage2)

### Absolute path to page in parent folder

With file extension:

[Home](/Home.md) **Not found**

Without file extension:

[Home](/Home) **????**

### Absolute path to page in subfolder

With file extension:

[Test Page 3](/TestFolder/SubFolder/TestPage3.md) **Not found**

Without file extension:

[Test Page 3](/TestFolder/SubFolder/TestPage3) **Not found**

### Wiki page name in same folder

[[TestPage2]]

[[TestPage2|Test Page 2]]

[[Test Page 2|TestPage2]]

### Wiki page name in parent folder

[[Home]]

[[Home|Home Text]]

[[Home Text|Home]]

### Wiki page name in subfolder

[[TestPage3]]

[[TestPage3|Test Page 3]]

[[Test Page 3|TestPage3]]
