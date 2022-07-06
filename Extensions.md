### Extension methods/functions
```
fun String.hasSpace(): Boolean {
    return this.contains(" ")
}
println("Hai".hasSpace()) // returns false
println("Hello world".hasSpace()) // returns true

```

### Extension property
```
val String.hasSpace: Boolean
   get() = this.contains(" ")

println("Hai".hasSpace) // returns false
println("Hello world".hasSpace) // returns true

```
extension properties cant have backing fields. So initialisation is not possible.
