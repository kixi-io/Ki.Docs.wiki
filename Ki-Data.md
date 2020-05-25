## Introduction

Ki Data (KD) is a simple and concise declarative language used to describe typed values, ranges, lists, maps, trees and grids. XML is an excellent format for marking up documents and embedding in free form text, but it can be a cumbersome for expressing basic datastructures. KD is ideal for configuration files, serialization formats, log entries, etc.

KD utilizes the portable Key Type System (KTS), which it shares with KM and KS. It utilizes a simple API available for Ki Supported platforms.

```
nums 3 5 7 11 prime=true
```

Above we have a tag `nums` with four int values and an attribute `prime`. In Java we can access this tag like so:
```
Tag tag = SDL.parse("nums 3 5 7 11 prime=true").getChild("nums");
List<Integer> tag = numTag.getValues<Integer>();
boolean prime = tag.getAttribute("prime");
```


