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


### What happens if we don't mention var/val to the parameters in primary constructor of kotlin.

```
 class Rectangle(height: Double, val length: Double) {
     val perimeter = (height + length) * 2
  }
```
 Adding  var/val to constructor parameters is optional. if we add then compiler will treat them as member variables. If not, it will treat them as arguments for constructor only. 
In above sample code, it will create only 2 member variable 'perimeter, length'.

### Types:
* In Kotlin, everything is an object in the sense that we can call member functions and properties on any variable
* Unlike some other languages, there are no implicit widening conversions for numbers in Kotlin. For example, a function with a Double parameter can be called only on Double values, but not Float, Int, or other numeric values.
* Some types can have a special internal representation - for example, numbers, characters and booleans can be represented as primitive values at runtime - but to the user they look like ordinary classes.
```
 val one = 1     => Decompiled version int one  = 1
 val oneLong = 1L  ==>  long oneLong = 1L

one.times(3)    ==> int var10000 = one * 3
```

### Constructor
* A kotlin class may or maynot have constuctor.
   class Person
* A kotlin code can have one primary and many secondary constructors.
```
    class Person(name:String, age:Int)  - name and age are just constructor parameters.
    class Person(var name:String, var age:Int)  - name and age are constructor parameters and member variables for class too.
    class Person @Inject constructor(var name:String, var age:Int) - "constructor" keyword is only needed when we want to define modifiers or annotations.
```
* Unlike java, primary constructor in kotlin just have variables initialization not logic. we can write logic in "init" block. 
* A class can have multiple init blocks. they will be executed from top to bottom.
* In decompiled java code, A constructor will be created from primary constructor params and init blocks will be converted as statements.
 Kotlin:
```
  class Person(var name:String, val age:Int) {
    init {
        println("First initializer block that prints $name")
    }
    init {
        println("Second initializer block that prints ${name.length}")
    }

}

``` 
Decompiled Java:
```
public final class Person {
   @NotNull
   private String name;
   private final int age;

   @NotNull
   public final String getName() {
      return this.name;
   }

   public final void setName(@NotNull String var1) {
      Intrinsics.checkNotNullParameter(var1, "<set-?>");
      this.name = var1;
   }

   public final int getAge() {
      return this.age;
   }

   public Person(@NotNull String name, int age) {
      Intrinsics.checkNotNullParameter(name, "name");
      super();
      this.name = name;
      this.age = age;
      String var3 = "First initializer block that prints " + this.name;
      boolean var4 = false;
      System.out.println(var3);
      var3 = "Second initializer block that prints " + this.name.length();
      var4 = false;
      System.out.println(var3);
   }
}
```

  


