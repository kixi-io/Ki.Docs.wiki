## Introduction

Ki Data (KD) is a simple and concise declarative language used to describe typed values, ranges, lists, maps, trees and grids. Although XML is an excellent format for marking up documents and embedding in free form text, it can be a cumbersome for expressing basic data structures. KD is ideal for configuration and build files, serialization formats, UI definitions and log entries (formatting and parsing).

**Example**
```
favorite_books {
  book "Lord of the Rings" author="J. R. R. Tolkien" published=1937/9/21
  book "Dune" author="Frank Herbert" published=1965/8/1
}
```

KD uses the portable Ki Type System, which it shares with Ki Markup and Ki Script. In the example above the value of the "published" attribute is a date object, not a string. Ki's intuitive API is available for supported platforms.

## Structure of a Tag

The structure of a tag is:
```
   namespace:name value(s) attribute(s)
```

A tag must have either a name or, in the case of an anonymous tag, a value. All other components are optional. Following are examples of tag definitions:










