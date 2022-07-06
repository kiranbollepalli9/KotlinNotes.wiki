### Restrictions
* Restrictions can be single or multiple.
* We can add further restriction at function level.

```
open class Entity(val id: Int)
class Customer(id: Int) : Entity(id)

// Add restrictions for generics
class Repository<T: Entity> {
    fun save( entity: T) {
        if(entity.id != null) {
            // some logic
        }
    }
}

// Add multiple restrictions using 'where'
class SerializableRepository<T> where T: Entity, T: Serializable {
    fun save( entity: T) {
        if(entity.id != null) {
            // some logic
        }
    }
    // We can have function level restrictions. This functionality is only available for Serializable
    fun <T: Serializable> saveToFile(data: T) {
        // some logic
    }
}

```
