### Constructor
* A kotlin class may or maynot have constuctor.
* A kotlin code can have one primary and many secondary constructors.
```
    class Person
    class Person(name:String, age:Int)  - name and age are just constructor parameters.
    class Person(var name:String, var age:Int)  - name and age are constructor parameters and member variables for class too.
    class Person @Inject constructor(var name:String, var age:Int) - "constructor" keyword is only needed when we want to define modifiers or annotations.
```
* Unlike java, primary constructor in kotlin just have variables initialization not logic. we can write logic in "init" block. 
* A class can have multiple init blocks. they will be executed from top to bottom.
* In decompiled java code, A constructor will be created from primary constructor params and init blocks will be converted as statements of constructor.
* Due to above reason, primary constructor params can be used in init blocks directly but not  Secondary constructor params.
* Due to same reason, init blocks are executed before secondary constructor bodies.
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
* Secondary Constructor:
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

Abstract class:
* Unlike Java, a kotlin abstract class should have at least one abstract function.
