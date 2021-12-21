### There are several ways in which you can safely work with null types, such as the following ones:
* Safe calls:
    * If the variable is non-null we can safe to call.<br>
    ```
      var languages = listOf("Kotlin", "Java", "c++")
      languages.isNotEmpty() // okay
    ```

    * If the variable is null then,
    ```
     var languages: List<String>? = null
      languages?.isNotEmpty() // okay
      languages?.get(0)?.toLowerCase() // returns null safely if there is any null in chain. If not value.
     
     student?.favoriteSubject = subject[0] // If student is not null then subject will be assigned otherwise no.

    ```

* Non-null assertions.
* Conditions
* Elvis operator
* Safe casts.