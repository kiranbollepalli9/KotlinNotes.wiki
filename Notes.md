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