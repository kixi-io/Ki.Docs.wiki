TODO:
* Strings (sort out literal strings, multiline and escaping)
* List supported time zone common names
* Consider Country Code : Timezone Common Name - example US:CST, CN:CST
* Reference standards used for literals

## Introduction

Ki Data (KD) is a simple and concise declarative language used to describe typed values, ranges, lists, maps, trees and grids. Although XML is an excellent format for marking up documents and embedding tags in free form text, it can be a cumbersome for expressing basic data structures. KD is designed to be readable at a glance. 

KD is ideal for uses ranging from build files and object serialization to UI layouts and automation scripts. Its rich types and high precision scalars make it well suited for apps in areas such as finance and STEM. In addition to data structures, KD provides portable higher order types for URLs, versions, dates, times, durations and ranges. 

**Examples**
```
favorite_books {
  book "The Hobbit" author="J. R. R. Tolkien" published=1937/9/21
  book "Dune" author="Frank Herbert" published=1965/8/1
}

requires {
  module http://kixi.io/packages/widgets version = 5.2.beta-2 .. 5.9
  module http://kixi.io/packages/kd version = 5.0.0 .. _
}
```

KD uses the portable Ki Type System, which it shares with Ki Markup and Ki Script. In the example above the value of the "published" attribute is a date object, not a string. Ki's intuitive API is available for supported platforms.

## Structure of a Tag

The structure of a tag is:
```
  namespace:name value(s) attribute(s) {
    children
  }
```

A tag must have either a name or, in the case of an anonymous tag, a value. All other components are optional. If the name portion is omitted the tag name defaults to the empty string (""). Names and namespaces are identifiers.

For values and child tags, order is significant and duplicates are allowed. For attributes, order is not significant and duplicates are not allowed.

Following are examples of tag definitions:

1. A name: `book`
2. A name with a value: `book "Lord of the Rings"`
3. A name with a list: `nums 3 5 7 11`
4. A name with attributes:
``` 
pets chihuahua="small" dalmation="hyper" mastiff="big"
```
5. A tree of tags (i.e. tags with children)
``` 
plants {
    trees {
        deciduous {
            elm
            oak
        }
    }
}
```
6. A matrix
``` 
myMatrix {
   4  2  5
   2  8  2
   4  2  1
}
```
7. A Tree of Nodes with Values and Attributes**
```
folder "myFiles" color="yellow" protection=on {
    folder "my images" {
        file "myHouse.jpg" color=true date=2005/11/05
        file "myCar.jpg" color=false date=2002/01/05
    }
    folder "my documents" {
        document "resume.pdf"
    }
}
```

Children are tags and may be nested to an arbitrary depth. They are indented by convention but tabs are not significant in the language.

Tags can be listed separated by semicolons on the same line:

```
    tag1; tag2 "a value"; tag3 name="foo"
```

## Anonymous Tags

Tags with no name are known as anonymous tags. They are automatically assigned the empty string ("") as their name.

**Example: An Anonymous Tag**

```
greetings {
   "hello" language="English"
}

# If we have a handle on the "greetings" tag we can access the
# anonymous child tag by calling
#    Tag child1 = greetingTag.getChild(0)
```

**Note**: Anonymous tags must have at least one value

Anonymous tags must have one or more values. They cannot contain only attributes. This design decision was taken to avoid confusion between a tag with a single value and an anonymous tag containing only one attribute.

```
# Not allowed: An anonymous tag with a single attribute (and no values)...
size=5

# ...because it could easily be confused with a tag having a single value
size 5
```

## Identifiers

An Ki identifier starts with a unicode letter, emoji or underscore (\_) followed by zero or more unicode letters, numbers, underscores (\_), and dollar signs ($). Examples of valid identifiers are:

* myName
* _myName
* 😀myName
* myName123
* my_name
* my_name_

## Literals

KD supports 19 literal types, many of which have subtypes. They are:

| Type | Description | Example | Notes |
| ---- | ----------- | ------- | ----- |
| String | Unicode text | "hello", "ท้องฟ้า", "대양" | |
| Char | Unicode character | 'A', 'Ж', '桜' | |
| Int | 32 bit signed integer | 123, 424_235_412 | Optional underscores for legibility |
| Long | 64 bit signed integer | 123L, 424_235_412L | |
| Float | 32 bit signed float | 123.43F, 123.43f | |
| Double | 64 bit signed float | 123.43, 123.43D, 123d | |
| Decimal | 128+ bits signed | 123.44M, 123.44m | Highest precision for each platform<sup>*</sup> |
| Boolean | boolean | true, false | |
| URL | URL | https://www.nasa.gov, ldap://ds.example.com:389 | |
| Date | simple date | 2005/12/05, 1592/4/8 | See See [Date](#Date) |
| LocalDateTime | local date & time | 2021/12/05@05:21:23.53 | See [LocalDateTime](#LocalDateTime) |
| ZonedDateTime | date & time w/ zone | 2021/12/05@05:21:23.53-Z | See [ZonedDateTime](#ZonedDateTime) |
| Duration | length of time |  12:74:42, 23day:05:21:23.53, 85ms | See [Duration](#Duration) |
| Version | Version descriptor | 4.2.5, 5.2-beta, 2.8.5-alpha-2 | See [Version](#Version) |
| Range | Range for comparables | 2..5, 2.0..<3.5, 2.0<.._ | See [Range](#Range) |
| Base64 | Base64 binary encoding | .base64(sdf789GSfsb2+3324sf2) | See [Base64](#Base64) |
| List | Ordered list | [1 2 3], [4, 5, 6], ['a' 'b' 'c'] | Commas optional; See [List](#List) |
| Map | Set of key=value pairs |  [name="Rufus" color="rust"], ['a'=1, 'c'=3] | Commas optional; See [Map](#Map) |
| nil | Absence of a value | nil, null | |


#### Notes
<sup>*</sup>For platforms that do not support this level of precision, decimal should resolve to the most accurate decimal representation possible and produce a warning.

### String

There are two ways to write a string literal. Double quoted literals begin and end with a double quote ("). They cannot span lines unless the new line is escaped. If the new line is escaped, all white space to the left of the first non-whitespace character in the next line is ignored. For example, if we write

```
test "john \
    doe"
```

The test tag's value will be "john doe". The space before the escape is preserved, but the space before the "d" in "doe" is ignored. White space characters (\n\r\t ), backslashes () and double quotes (") must be escaped in double quote literals.

**Examples: Double Quote String Literals**

```
name "hello"
line "he said \"hello there\""
whitespace "item1\titem2\nitem3\titem4"
continued "this is a long line \
    of text"
```

The second type of string literal is the backquote (`) literal. It functions much like D's backquote strings, Python's triple quote (""") or C#'s at quote (@""). All characters including whitespace between backquotes are preserved. It is not necessary (or possible) to escape any type of character in a backquote literal.

**Examples: Backquote String Literals**

```
winfile `c:\directory\myfile.xls`
talk `I said "something"`
xml `
<product>
   <shoes color="blue"/>
</product>
`
regex `\w+\.suite\(\)`
```

**Note**: KD interprets new lines in backquote String literals as a single new line character (\n) regardless of the platform.

<a name="DateTime"></a>
### Date and DateTime Literals
KD's date and time related types are:
* **Date** A simple date with year/month/day.
* **LocalDateTime** A local (relative) DateTime with year/month/day@hour:minute(:second(.fractional_secong)?)?
* **ZonedDateTime** A DateTime with a time zone (see below)
_Note: A time of day can be represented by using a [Duration](#Duration) treated as an offset from midnight._

For LocalDateTime and ZonedDateTime single digit month of the year, day of the month, hour, second and fractional second do not require leading zero padding when parsed. Zeros will be used in the canonical representation of single digit months of the year, days of the month and hours of the day, but not seconds of the minute or fractional seconds. For example, and input of `2020/5/9@2:53:2.5` will be parsed correctly, and will output: `2020/05/09@02:53:2.5`.

Note: Fractional second accuracy goes to 9 digits (i.e. nanoseconds). You can use underscores to improve legibility. Example: `8.352_432_632` for 8.352432632 seconds.

<a name="Date"></a>
#### Date
Date literals in KD are specified as year/month/day. Examples:
* 2005/12/05
* 2020/09/18
* 2020/9/18

<a name="LocalDateTime"></a>
#### LocalDateTime
Local DateTime literals don't specify a time zone. They are to be interpreted as local (relative) time. The timezone is never set, and is to be considered relative to the time and place of the reader.

Format: yyyy/mm/dd@hh:mm(:ss)?(.xxxxxxxxx)?

| Example  | Description |
| ------------- | ------------- |
| 2005/09/05@05:08:03.532 | Date and time with all components zero padded (canonical form) |
| 2020/9/9@05:08:3.532 |  | Date and time with zero padding omitted |

<a name="ZonedDateTime"></a>
#### ZonedDateTime
ZonedDateTime literals specify a date, time and zone. Zones may be specified by -Z (UTC), (+|-)offset, common name or ID. Examples:

Format: yyyy/mm/dd@hh:mm(:ss)?(.xxxxxxxxx)?(-("Z" |  UTCOffset | ZoneID  | ZoneName))?

| Example  | Description |
| ------------- | ------------- |
| 2005/12/05@05:21:23.532-Z or 2005/12/5@05:21:23.532-UTC | UTC (no offset) |
| 2005/12/05@05:21:23.532-JST | Supported common named TimeZone: Japan Standard Time |
| 2005/12/05@05:21:23.532(America/Los_Angeles) | TimeZone ID from the [ICANN supported IANA database](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) |
| 2005/12/05@05:21:23.532-UTC+2 or 2005/12/05@05:21:23.532-UTC+02 | Offset: 2 hours after Z |
| 2005/12/5@05:21:23.532-UTC+2:30 or 2005/12/05@05:21:23.532-UTC+02:30 | Offset: 2.5 hours after Z |
| 2005/12/05@05:21:23.532-UTC-2 # Offset: 2 hours after UTC (Z) | Offset: 2 hours before Z |

Note: For clarity and interop between systems, it is recommended that zoned DateTime literals use Z (UTC-00:00) or UTC with an offset. Common named zones can be confused due to DST (daylight savings time) and clashes such as US CST and Chinese CST. Common zone names, such as PST (US Pacific Time) and JST (Japanese Standard Time) are accepted for compatibility with legacy systems. For practical purposes a list of 15 commonly used names are supported (see below). For all others use Z, UTC offsets, or IANA TZ database IDs such as (Europe/Budapest).

#### Supported Time Zone Common Names

TODO: List supported common names, 2 letter country code : common name

<a name="Duration"></a>
### Duration

Ki Duration literals represent a length of time (which may be negative.) Duration literals are useful for expressing the duration of an event, intervals, or chronological distances from a reference point.

#### Examples: Duration Literals
| Example                   | Description                                               |
| ------------------------- | --------------------------------------------------------- |
| 03:00:00 or 3h            | 3 hours |
| 00:12:00 or 12min         | 12 minutes |
| 00:00:42 or 42s           | 42 seconds | 
| 00:12:32.423              | 12 minutes, 32 seconds, 423 milliseconds |
| 00:01:32.000_002_584      | 12 minutes, 32 seconds, 2,584 nanoseconds |
| 30day:15:23:04.023 #      | 30 days, 15 hours, 23 mins, 4 secs, 23 milliseconds |
| -00:02:30                 | 2 hours and 30 minutes ago |
| -2d:00:04:00              | About 2 days ago |
| 15day                     | 15 days |
| hours 16h                 | 16 hours |
| 23min                     | 23 minutes |
| 2.5min # =150s            | 2.5 minutes |
| 15s                       | 15 seconds |
| 10.25s                    | 10.25 seconds |
| 12ms                      | 12 milliseconds | 
| 54664ns                   | 54,664 nanoseconds |
| 3day..5day                | 3 to 5 days (inclusive) |
| hourRange 1h..<10h        | Between 1 and 10 hours (exclusive-right) |

#### Notes
* Unless you are using a single number with units specified, hours, minutes, and seconds are required. Days and milliseconds are optional.
* If the day component is included it must be suffixed with the unit `day`.

<a name="Version"></a>
### Version

The KD Version type uses a simple schema based on [Semantic Versioning 2](https://semver.org). All numeric components
must be zero or positive integers. 

Format: `major('.'minor('.'micro)?)?('-'qualifier(('-')?qualiferNumber)?)?`

#### Version Components
| Component | Role | Description |
| --------- | ---- |----------- |
| major | Major feature release, possible breaking changes | positive integer |
| minor | Minor feature release, no breaking changes | positive integer |
| micro | Bug fixes and performance enhancement | positive integer |
| qualifier | Text label, e.g. "alpha", "beta" or "RC" | Unicode string |
| qualifierNumber | A positive integer (requires a qualifier) | positive integer |

#### Comparing Versions
For the purpose of comparison and inclusion in ranges, the sort order compares numeric components and qualifier, if
present, ignoring case. Versions that have qualifiers are sorted below versions that are otherwise equal without a
qualifier (e.g. 5.2-alpha is lower than 5.2). Qualifiers are sorted by alphabetical ordering (case insensitive), and
finally the qualifier number, if present, is compared.

#### Examples
1. 5.2.7
2. 5-beta
3. 5.2-alpha
4. 5.2.7-rc
5. 5-beta-1
6. 5-beta1 # same as above (dash is optional)
7. 5.2-alpha-3
8. 5.2.7-rc-5

<a name="Range"></a>
### Range

Ranges can be created for all KD types (numbers, chars, Strings, etc.) They can be inclusive or exclusive on either side. They can also be open on either side. Here are some examples:

| Example              | Description                                               |
| -------------------- | --------------------------------------------------------- |
| 1..5                 | Int Range 1 - 5 (inclusive)                               |
| 5.0<..<15.0          | Double Range > 5, < 15 (exclusive)                        |
| 2<..17               | Int Range > 2, <= 17 (exclusive-left)                     |
| 6..<12               | Int Range >= 6, < 12, (exclusive-right)                   |
| 6.._                 | Int Range >= 6  (open-right)                              |
| _..100               | Int Range <= 100 or less (open-left)                      |
| 8<.._                | Double Range > 8, (exclusive-left, open-right)            |
| 'a'..'f'             | Char Range >= 'a', <='f' (inclusive)                      |
| 7.2.5-beta-2.._      | Version Range, >= 7.2.5-beta-2 (inclusive, open-right)    |
| 4h..<10h             | Duration Range >= 4 hours, <= 10 hours, (exclusive-right) |

### Base64

Base64 literals are binary encodings of data. KD uses standard (canonical) Base64 encoding as specified in
[RFC 4648](https://tools.ietf.org/html/rfc4648#section-4).

Format: `.Base64(encoding_chars)`

#### Examples: Bin64 Literals
```
key .base64(sdf789GSfsb2+3324sf2) name="my key"
image .base64(
    R3df789GSfsb2edfSFSDF
    uikuikk2349GSfsb2edfS
    vFSDFR3df789GSfsb2edf
)
upload from="ikayzo.org" data=.base64[
    R3df789GSfsb2edfSFSDF
    uikuikk2349GSfsb2edfS
    vFSDFR3df789GSfsb2edf
]
```

<a name="List"></a>
### List

KD Lists are written in square brackets with space and/or comma separated values. Examples:
* `[1, 2, 3, 4] # List of Ints`
* `[5 6 7 8] # Commas are optional`
* `['a' 'b' 'c'] # List of Chars`
* `[[1 2] [3 4]] # List of Lists`
* `friends ["Pedro", "Rika", "Naisha"] type="closest" # Tag with a List value and an attribute`

<a name="Map"></a>
### Map

KD maps are written in square brackets with entry pairs separated by `=`. Examples:
* `[Spanish="hola", Fijian="Bula"] # Keys using naked (quoteless) strings`
* `[Spanish="hola" Fijian="Bula"] # Commas are optional.`
* `['a'="Ant", 'b'="Bird"] # Keys and values can be any KD type, including Lists and Maps.`

<a name="Grid"></a>
### Grid
Grids in KD are really just a list of lists made from the values of anonymous children tags. They are an API feature rather than a language feature.
```
matrix {
   1  2  3
   4  5  6
   7  8  9
}

// In Kotlin you would access the matrix as a list of rows:

var rows = tag.getChild("matrix").childrenValues as List<List<Int>>
```
*Note: In the future the Ki.Core library may introduce a generic grid type for use by KD.*

## Comments

KD supports single line comments beginning with `#` or `//` and C-style multiline comments that begin with `/*` and end with `*/`. Multiline comments can be nested. Examples:

```
myInts 1 2 /* 3 */ 4 # note: this list will contain 1, 2 and 4

tag1 "fee"
/*
tag2 "fi"
tag3 "fo"
*/
tag4 "fum" // We are done!
```

## KD Files

KD files (any file ending with the extension .kd) should always be encoded using UTF-8. The use of unicode escaping (such as the \uxxxx format used by Java and C#) is not supported or required. Non ASCII characters should be entered directly using a UTF-8 capable editor.

**Note**: ASCII is transparently encoded in UTF8, so ASCII files can be used if only ASCII characters are required.

## Example KD File

```
# a tag having only a name
my_tag

# three tags acting as name value pairs
given_name "Akiko"
family_name "Johnson"
height 68
daily_reading 1h..2h # 1 to 2 hours

# a tag with a value list
person "Akiko" "Johnson" 68 kids=["Yuka" "Naoki"]

# a tag with attributes
person first_name="Akiko" last_name="Johnson" height=68

# a tag with values and attributes
person Akiko Johnson height=60 # Values are using quoteless strings

# a tag with attributes using namespaces
person name:first-name="Akiko" name:last-name="Johnson"

# a tag with values, attributes, namespaces, and children
my_namespace:person "Akiko" "Johnson" dimensions:height=68 {
    son "Nouhiro" "Johnson"
    daughter "Sabrina" "Johnson" location="Italy" {
        hobbies "swimming" "surfing"
        languages English Italian 
        books_per_week 2..4 // range from 2 to 4
        smoker false
    }
}   

# -----------------------------------------------------------------

# a log entry
#     note - this tag has two values (date_time and string) and an 
#            attribute (error)
entry 2005/11/23@10:14:23.253-GMT "Something bad happened" error=true

# a long line
mylist "something" "another" true "shoe" 2002/12/13 "rock" \
    "morestuff" "sink" "penny" 12:15:23.425
   
# anonymous tag examples

files {
    "/folder1/file.txt"
    "/file2.txt"
}
    
# To retrieve the files as a list of strings using Java
#
#     var files = tag.getChild("files").getChildrenValues();
# 
# We use the empty string ("") because the files tag has two children, each of 
# which are anonymous tags (values with no name.)  These tags are assigned
# the empty string ("").
```

## Uses

Because of its terse syntax and type inference capabilities, KD is ideally suited to applications such as:
* Configuration Files
* Build Files
* Property Files
* Object Serialization
* Rules engines
* Automation scripts
* UI Layouts (forms, etc.)
* Log files (formatting and parsing)

KD was designed to be language agnostic. Currently the JVM API is in beta. It is written in Kotlin with annotations that make it easy to access in Java and other JVM languages such as Scala and JRuby. The next supported language will be Swift followed by C#.

## References

#### The following languages were researched during the development of KD for the purpose of defining base types and literal formats:
| Declarative Languages | General Purpose (for types) | 
| --------------------- | --------------------------- |
| [XML](http://www.w3.org/XML/) | [Swift](https://swift.org/documentation/) |
| [YAML](http://www.yaml.org/) | [Kotlin](https://kotlinlang.org/) |
| [RDF](http://www.w3.org/RDF/) | [Java](https://docs.oracle.com/javase/specs/jls/se14/html/index.html) |
| [PYX](http://www.xml.com/pub/a/2000/03/15/feature/index.html) (link from Pat Niemeyer) | [C#](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/) | [Python](http://www.python.org/) |
| [JSON](http://www.json.org/) | [Ruby](http://www.ruby-lang.org/en/) |
| [OGML](http://wwwhome.cs.utwente.nl/~laarman/ogml/) | [TypeScript](https://www.typescriptlang.org/) |

