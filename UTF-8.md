**Q: Why isn't there some kind of header that specifies the encoding of KD files?**

A: Because this isn't 1990. Everything in KD is UTF-8. It can encode every code point in Unicode and is used by 95+% of everything. If you aren't using UTF-8 and you aren't working on the internal representation of Strings in memory for some type of runtime system you are doing it wrong.