### Extension methods/functions

### Extension property
```
val String.hasSpace: Boolean
   get() = this.contains(" ")

println("Hai".hasSpace) // returns false
println("Hello world".hasSpace) // returns true

```
extension properties cant have backing fields. So initialisation is not possible.
