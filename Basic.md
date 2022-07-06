### Package and Imports:
* We can add any package name to kotlin file it may or may not match with file location.
* Adding package name is optional.
* If two import class names are clashing we can avoid ambiguity by using  "as" key word.
```
import com.sample.Message 
import com.anoothersample.Message as testMessage
```
### How kotlin main() will work?
```
fun main() {
   print("hello world")
}
```
* If we observe decompiled bytecode and generated java file. It will generate public final class <filename>Kt. 
* It will create public static void main (String[] var0).
* It will create corresponding main() of kotlin file we wrote and call it from main(String[] var0) method.
* In kotlin file it looks like it is totally different from java i.e., main function no need to be wrapped in class. But under the hood, kotlin compiler generates code for us.

### Kotlin vs Java
* Any  === Object - Just like java. Any is common/default super class. It has 3 methods, equals(), hashcode(). toString().
* val   === final
* var   === non final variable.
* Unit  === void. unlike in java if a function/method don't return any value we dont need to explicitly mention Unit in function signature.
* is === instanceof. "is" will check and cast too that means we can directly call methods on casted object. Behind the scenes (decomiled code), it will add casting every time we use. ex:((String)x) 
* abstract class: unlike java, a kotlin abstract class should have atmleast one abstract method.

### Types:
* In Kotlin, everything is an object in the sense that we can call member functions and properties on any variable
* Unlike some other languages, there are no implicit widening conversions for numbers in Kotlin. For example, a function with a Double parameter can be called only on Double values, but not Float, Int, or other numeric values.
* Some types can have a special internal representation - for example, numbers, characters and booleans can be represented as primitive values at runtime - but to the user they look like ordinary classes.
```
 val one = 1     => Decompiled version int one  = 1
 val oneLong = 1L  ==>  long oneLong = 1L

one.times(3)    ==> int var10000 = one * 3
```

### Const:
* Const  === compile-time constants.
* Only primitive and string types are allowed. Custom classes as const not allowed.
* It must be top-level property or a member of an object declaration or a component object.
* It can not have a custom getter.
* Only "val" type can be used for const.
* As per decompiled code,  When we use const property in a method, internally it will create new variable with the value instead of referring it. That might be the reason for primitives/string type restriction.

### lateinit:
* It is used only on "var" types.

  Ex: lateinit var lazyData: String
* It is used only for non-null values.
* It can not be used on primitive data types like Int etc. Maybe decompiled code initializes primitive datatypes that why.
* If we use lateinit property before initializing then we get an exception.
* To check is property initialized or not use "isInitialized".

### **isInitialized**  unresolved reference error
```
lateinit var lazyData: String

fun doSomething() {
   if(lazyData.isInitialized) {  -- Compilation error.
   }
}
```
Solution: this::lazyData.isInitialized [#unresolved-reference-unresolved-reference-isinitialized](https://stackoverflow.com/questions/47052164/unresolved-reference-unresolved-reference-isinitialized)

### Backing field & Backing Property
* A Backing Field is just a field that will be generated for a property in a class only if it uses the default implementation of at least one of the accessors. In following example 'field' is backing filed.
```
lass User{
    var firstName : String  
        get() = field
        set(value) {field = value}
    
   var lastName : String  
        get() = field
        set(value) {field = value}
}
```
For more details, https://medium.com/@nomanr/backing-field-in-kotlin-explained-9f903f27946c
