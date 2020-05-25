## Introduction

Ki Data (KD) is a simple and concise declarative language used to describe typed values, ranges, lists, maps, trees and grids. It utilizes the portable Key Type System (KTS) and a simple API available for Ki Supported platforms. Examples:

```
nums 3 5 7 11 prime=true
```

Above we have a tag `nums` with four int values and an attribute `prime`. In Java we can access this tag like so:
```java
Tag tag = SDL.parse("nums 3 5 7 11 prime=true").getChild("nums");
List<Integer> tag = numTag.getValues<Integer>();
boolean prime = tag.getAttribute("prime");
```


