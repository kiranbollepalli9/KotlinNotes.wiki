### Constructor
* A kotlin class may or maynot have constuctor.
* A kotlin code can have one primary and many secondary constructors.
```
    class Person
    class Person(name:String, age:Int)  - name and age are just constructor parameters.
    class Person(var name:String, var age:Int)  - name and age are constructor parameters and member variables for class too.
    class Person @Inject constructor(var name:String, var age:Int) - "constructor" keyword is only needed when we want to define modifiers or annotations.
```
* Unlike java, primary constructor in kotlin just have params initialization not logic. we can write logic in "init" block. 
* A class can have multiple init blocks. they will be executed from top to bottom.
* In decompiled java code, A constructor will be created from primary constructor params and init blocks will be converted as statements of constructor.
* Due to above reason, primary constructor params can be used in init blocks directly but not  Secondary constructor params.
* Due to same reason, init blocks are executed before secondary constructor bodies.


<table>
<tr>
<th> Kotlin </th>
<th> Decompiled </th>
</tr>
<tr>
<td>

 ```java
  class Person(var name:String, val age:Int) {
    init {
        println("First initializer block that prints $name")
    }
    init {
        println("Second initializer block that prints ${name.length}")
    }

}

``` 
</td>

<td>

```java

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

</td>
</tr>
</table>

**What happens if we don't mention var/val to the parameters in primary constructor of kotlin?**

```
 class Rectangle(height: Double, val length: Double) {
     val perimeter = (height + length) * 2
  }
```
 Adding  var/val to constructor parameters is optional. if we add then compiler will treat them as member variables. If not, it will treat them as arguments for constructor only. 
In above sample code, it will create only 2 member variable 'perimeter, length'.

### Secondary Constructor
    * A kotlin class can have multiple secondary constructors.
    * If class has primary constructor, then each secondary constructor need to deligate to primary constructor, either directly or indirectly through another secondary constructor.
    * var / val on secondary constructor parameters are not allowed. i.e., secondary constructor params can not become member variables.
    * So, how to have member variables other than from primary constructor? using "lateinit var".

```
 lateinit var  lastName:String

      constructor( firstName: String, lName: String, age:Int ): this(firstName, age) {
           lastName = lName
      }
```
### Abstract class
* Unlike Java, a kotlin abstract class should have at least one abstract function.

### Inheritance

```
open class Base( open val data: String )

class Derived( override var data: String): Base(data)

```

```
open class Base( val data: String )

class Derived: Base {
    constructor(data:String):super(data) {
        
    }
}
```

* By default, all kotlin classes are final i.e., not inheritable. To make a class inheritable use "open" keyword before class declaration.
* "open" keyword is not required for abstract class.
* If derived class has primary constructor, then it should supply params for base class primary constructor. Refer above example.
* If derived class dont have primary constructor then secondary constructor should call base class primary constructor. Refer above example.
* We can override properties too by using "open" keyword for member variable. In derived class we need to use "override" keyword. While overriding, we can make val variable to var in derived class but not vice versa. Reason: val variable will generate getter method. when we change val variable as var in derived class it will use getter from superclass and adds setter method. If base class has var variable( it will have setter and getters), In derivedclass if we change it to val, it should have only getter. This restriction is not possible.

```
open class Shape { }

class Rectangle: Shape {} -- This gives a compilation error saying we should call superclass constructor. 

class Rectangle: Shape() {} -- Valid

class Rectangle(): Shape() {} -- Valid

class Rectangle: Shape {
    constructor():super(){} -- Valid
}
```
* If a class is derived from a class and interface which has same function, there will be ambiguity for compiler while calling it from derived class. To avoid it we can specify which superclass method to call by using following notation. [#Overriding-rules](https://kotlinlang.org/docs/inheritance.html#overriding-rules)
```
 super<Base>.draw()
 super<CustomInterface>.draw()
```
* Inside an inner class, accessing the superclass of the outer class is done using the super keyword qualified with the outer class name: super@Outer
[#calling-the-superclass-implementation](https://kotlinlang.org/docs/inheritance.html#calling-the-superclass-implementation)

### Data Class
* Data class is like POJO (Plain Old Java Object) class in java.
* Rules of Data class:
    * It should have primary constructor.
    * It should have at least one param in primary constructor.
    * All params in primary constructor should be of type val / var. If you don't declare any of it, compiler will give error.
    * A data class can not be open, abstract, sealed or inner.
    * A data class can be extended from normal class.
    * A data class internally creates/generate equals(), hashcode(), toString(),copy() and componentN() methods.
    * A data class can have explicit implementation of hashcode(), equals() and toString(). If so, it will not generate corresponding method.
    * A data class can not have explicit impl of copy() or component(). 
    * Standard library data class Pair, Triple.
    * Compiler uses properties defined inside primary constructor for automatically generated methods. I will not consider properties defined in class body.

```
open class Name(fistName:String, lastName:String) {}

data class User(val fName: String, var lName: String, val age: Int): Name(fName, lName) {

   private lateinit var address: String  // This will not be considered for equals, copy etc generated methods.

    override fun toString(): String {
        return "UserInfo(fName=" + this.fName +
                ", lName=" + this.lName +
                ", address=" + this.address +
                ", age=" + this.age + ")";
    }
}

```
  
### Sealed Classes
* Sealed class has best of Enum + Abstract classes features.
* Like Enum number, it will have a restricted number of hierarchies/inheritance. It is achieved by defining all hierarchies in same file. If you extend sealed class in another file compiler will give an error.
* Enum's subtypes contain homogenous and constant states. But each Sealed class subtypes/hierarchies can have hetrogenous and can have different state.
```
enum class Result(message:String) {
  SUCCESS("success"),
  ERROR("error")
}

```
```
sealed class Result {  // Valid - It will create static inner classes Success, Error inside Result class and extends Result abstract class.
    data class Success(val data: Data) : Result()
    data class Error(val exception: Exception) : Result()
}

sealed class Result // Valid - It will create two classes extending Result abstract class.
 data class Success(val data: Data) : Result()
 data class Error(val exception: Exception) : Result()

```
* As we see, subclasses not necessarily to be inside sealed class. They can be outside too but only restriction is, all subtypes should be on same file.
* Like abstract class, a sealed class have multiple subclasses. A abstract class can be inherited from a class of any module/package. But for sealed class all subclasses should be in same file.
* A sealed class can in inherited from a dataclass/ class / sealed class / object class.
* Since sealed class is a finite set of subtypes, while using sealed class in when statement, IDE will autofill the possible subtypes. This is adv over abstract class. [#Mindorks-Sealed-class](https://blog.mindorks.com/learn-kotlin-sealed-classes)

# Object expression and declaration
* Sometimes you need to create object that is a slight modification of some class, without explicitly declaring sub-class. This is achieved using object expression. It is just like an declaring anonymous inner class in java.

Ex #1:

<table>
<tr>
<th> Kotlin </th>
<th> Decompiled </th>
</tr>
<tr>
<td>

```java
object AnotherClass {
    fun anotherNamedFun() {
    }
}
AnotherClass.anotherNamedFun()
```

</td>
<td>

```java
public final class AnotherClass {
   @NotNull
   public static final AnotherClass INSTANCE;

   public final void anotherNamedFun() {
   }

   private AnotherClass() {
   }

   static {
      AnotherClass var0 = new AnotherClass();
      INSTANCE = var0;
   }
}

 AnotherClass.INSTANCE.anotherNamedFun(); // While calling.

```


</td>
</tr>
</table>

* As you see above, for object declaration it will create a class with single instance and when we call a method, it is actually using created single instance. So, it is not static implementation, it is singleton implementation.

Ex #2:

<table>
<tr>
<th> Kotlin </th>
<th> Decompiled </th>
</tr>
<tr>
<td>

```java

open class AnotherClass {
    open fun anotherNamedFun() {
    }
}

var anotherObject = object: AnotherClass() { // object expression.
     override fun anotherNamedFun() {
    }
}

anotherObject.anotherNamedFun()

```
</td>
<td>

```java
public class AnotherClass {
   public void anotherNamedFun() {
   }
}

private static AnotherClass anotherObject = (AnotherClass)(new AnotherClass() {
      public void anotherNamedFun() {
      }
   });

anotherObject.anotherNamedFun();

```

</td>
</tr>
</table>

* Above example is equalent to anonymous inner class of java.
* An Object declaration inside a class is marked with `companion` keyword.
<table>
<tr>
<th> Kotlin </th>
<th> Decompiled </th>
</tr>
<tr>
<td>

```java

class MyClass {
    companion object Factory {   // This name is optional.
        fun create(): MyClass = MyClass()
    }
}

MyClass.create() // Calling with Class name

```
</td>
<td>

```java

public final class MyClass {
   @NotNull
   public static final MyClass.Factory Factory = new MyClass.Factory((DefaultConstructorMarker)null);

   public static final class Factory { // If kotlin class don't give any name it uses `Companion` as class name.
      @NotNull
      public final MyClass create() {
         return new MyClass();
      }
      private Factory() {
      }
     ...
   }
}

 MyClass.Factory.create(); // Calling with single static instance.

```

</td>
</tr>
</table>

### invoke operator

```
class Data(val value: Int) {

    fun printData() {
        println(value)
    }

    companion object {
        const val DEFAULT =-1
        // factory method
        operator fun invoke(value: String): Data = Data(value.toInt())

        // overloading invoke operator
        operator fun invoke(): Data = Data(DEFAULT)
    }
}

Data(123).printData()

Data().printData()

```

### Nested class:

```
class DirectoryExplorer(val user: String) {

    class PermissionChecker {
        fun validatePermission() {
            // we can not access outer class variables ex: "user" can not be accessible.

            // functionality
        }
    }

    fun showList(path: String) {
        val permissionChecker = PermissionChecker()
        permissionChecker.validatePermission()
        // functionality
    }
}

val explorer = DirectoryExplorer("Kiran")

val permissionChecker = DirectoryExplorer.PermissionChecker() // valid
```
In above case we can directly access inner class and create instance of it. But inner class can not access outer class variables.

```
class DirectoryExplorer(val user: String) {

   inner class PermissionChecker { // added inner keyword
        fun validatePermission() {
            println(user) // we can now access outer class variables.
            
            // functionality
        }
    }

    fun showList(path: String) {
        val permissionChecker = PermissionChecker()
        permissionChecker.validatePermission()
        // functionality
    }
}

val explorer = DirectoryExplorer("Kiran")

val permissionChecker = DirectoryExplorer.PermissionChecker() // invalid.

val permissionChecker = DirectoryExplorer("Kiran").PermissionChecker() // valid.

val permissionChecker1 = explorer.PermissionChecker() // valid.

```
