KD Schema allows you to validate the structure of a tag tree and inject default values. Here is a Customer tag with a name and a premium attribute. The premium attribute defaults to `true`.
```
tag Customer name=String premium=true

# A Customers tag has one or more Customer children
Customers {
    Customer 0.._
}
```

This is a Kotlin example of how you can use this definition to validate a tag structure and inject values:
```
var schemaTag = KD.read("""
    tag Customer name=String premium=true

    # A Customers tag has one or more Customer children
    @Root tag Customers {
        Customer 0.._
    }
""")
var schema = Schema.make(schemaTag)

var doc = KD.read("""
Customers {
    # The premium attribute is optional because its default value is specified.
    Customer name="Hajime" 
    Customer name="Jason" premium=false
}
""")

schema.apply(doc)
println(doc)
```

...the output is:
```
Customers {
    Customer premium=true name="Hajime"
    Customer premium=false name="Jason"
}
```

