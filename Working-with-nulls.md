### There are several ways in which you can safely work with null types, such as the following ones:
* Safe calls:
    * If the variable is non-null we can safe to call.<br>
    ```
      var languages = listOf("Kotlin", "Java", "c++")
      languages.isNotEmpty() // okay
   ```
* Non-null assertions.
* Conditions
* Elvis operator
* Safe casts.