# Test Page 1

## Embedded images

![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png?raw=true)

### Current format without `?raw=true`

![JAR Files](https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png)

### Proposed format

[[https://github.com/smarkwal/jarhc/blob/master/docs/report-section-jar-files.png|alt=JARFiles]]

## Links

### Wiki page name in same folder

[[TestPage2]] **OK**

[[Test Page 2|TestPage2]] **OK**

[Test Page 3](TestPage2) **OK**

### Wiki page name in parent folder

[[Home]] **OK**

[[Home Text|Home]] **OK**

[Home](Home) **OK**

### Wiki page name in subfolder

[[TestPage3]] **OK**

[[Test Page 3|TestPage3]] **OK**

[Test Page 3](TestPage3) **OK**

### Absolute URLs with file name without extension

[Test Page 1](https://github.com/smarkwal/jarhc/wiki/TestPage1) **OK**
[Test Page 2](https://github.com/smarkwal/jarhc/wiki/TestPage2) **OK**
[Test Page 3](https://github.com/smarkwal/jarhc/wiki/TestPage3) **OK**

[Test Page 1](https://github.com/smarkwal/jarhc/wiki/TestFolder/TestPage1) **OK**
[Test Page 2](https://github.com/smarkwal/jarhc/wiki/TestFolder/TestPage2) **OK**
[Test Page 3](https://github.com/smarkwal/jarhc/wiki/TestFolder/SubFolderTestPage3) **OK**
