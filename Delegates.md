### Delegating member functions
### Delegating properties
### Built-in Delegates
* Delegates.vetoable : we want to set value based on some condition then we can use vetoable.
```
    var department: String by Delegates.vetoable("IT") { property, oldValue, newValue ->
        newValue.startsWith("S")
    }
```
* Delegates.observable: Used to observe changes in property.
```
    var reportingTo: String by Delegates.observable("Kiran") { property, oldValue, newValue ->
        println("$oldValue --- $newValue")
    }
```
* Delegates.notNull():

   [notNull delegate vs lateinit](https://discuss.kotlinlang.org/t/notnull-delegate-vs-lateinit/1923)

    * notNull creates an extra object for each property. The object is small, but if you have lots of properties, it can be significant for you.
    * You can’t use the notNull delegate with external injection tools that injects directly to Java fields;
    * You can’t create a lateinit property of the primitive type (Int, Long, etc).
    * lateinit is cheaper, but you can use only the delegate when your property has a primitive type.
   