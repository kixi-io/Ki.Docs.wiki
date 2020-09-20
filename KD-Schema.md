# KD Schema

KD Schema allows you to validate the structure of a tag tree and inject default values. Here is a Customer tag with a name and a premium attribute. The premium attribute defaults to `true`.

```
Customer name=String premium=true

# A Customers tag has one or more Customer children
Customers {
    Customer 0.._
}
```

