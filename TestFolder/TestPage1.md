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

[Test Page 2](TestPage2.md) **Create new page**

[Test Page 2](TestPage2) **OK**

### Relative path to page in parent folder

[Home](../Home.md) **Not found**

[Home](../Home) **Not found**

### Relative path to page in subfolder

[Test Page 3](SubFolder/TestPage3.md) **Create new page**

[Test Page 3](SubFolder/TestPage3) **Create new page**

### Absolute path to page in same folder

[Test Page 2](/TestFolder/TestPage2.md) **Not found**

[Test Page 2](/TestFolder/TestPage2) **Not found**

### Absolute path to page in parent folder

[Home](/Home.md) **Not found**

[Home](/Home) **Not found**

### Absolute path to page in subfolder

[Test Page 3](/TestFolder/SubFolder/TestPage3.md) **Not found**

[Test Page 3](/TestFolder/SubFolder/TestPage3) **Not found**

### Wiki page name in same folder

[[TestPage2]] **OK**

[[TestPage2|Test Page 2]] **Create new page**

[[Test Page 2|TestPage2]] **OK**

[Test Page 3](TestPage2) **?????**

### Wiki page name in parent folder

[[Home]] **OK**

[[Home|Home Text]] **Create new page**

[[Home Text|Home]] **OK**

[Home](Home) **?????**

### Wiki page name in subfolder

[[TestPage3]] **OK**

[[TestPage3|Test Page 3]] **Create new page**

[[Test Page 3|TestPage3]] **OK**

[Test Page 3](TestPage3) **?????**
