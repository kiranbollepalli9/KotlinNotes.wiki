### Interfaces
* An interface in kotlin, can not store state. They can contain a declaration of abstract methods and method implementations.
* An interface can have properties but they will not store state. They can be abstract or implementation of its accessors.
```
interface Named {
    val name: String // abstract
}

interface Person : Named {
    val firstName: String
    val lastName: String
          get() = "bollepalli" // only getter

    override val name: String get() = "$firstName $lastName" // impl of its accessor
}
```   

### Functional (SAM) interfaces:
* Functional interface means, interface with single abstract method and zero or more concrete methods.
* SAM - Single Abstract Method.
* Advantage is, we can use lambda expressions for implementation of single abstract method. So that we can avoid derived classes.

EX:
```
fun interface IntPredicate {
    fun accept(i: Int) : Boolean
}
```