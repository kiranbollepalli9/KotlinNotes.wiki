### Delegating member functions
### Delegating properties
### Built-in Delegates
* Delegates.vetoable : we want to set value based on some condition then we can use vetoable.
```
 var department: String by Delegates.vetoable("IT") { property, oldValue, newValue ->
        newValue.startsWith("S")
    }
```