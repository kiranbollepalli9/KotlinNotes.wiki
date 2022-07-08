* A coroutine is an instance of suspendable computation. It is conceptually similar to a thread, in the sense that it takes a block of code to run that works concurrently with the rest of the code. However, a coroutine is not bound to any particular thread. It may suspend its execution in one thread and resume in another one.
* Coroutines follow a principle of structured concurrency which means that new coroutines can be only launched in a specific [CoroutineScope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/index.html) which delimits the lifetime of the coroutine.
* Structured concurrency ensures that they are not lost and do not leak. An outer scope cannot complete until all its children coroutines complete. 
* Structured concurrency also ensures that any errors in the code are properly reported and are never lost.

### Coroutine Scope
### Scope Builder
### Coroutine Builder
#### runBlocking: 
* It is a coroutine builder that bridges the non-coroutine world of a regular fun main() and the code with coroutines inside of runBlocking { ... } curly braces. 
* The name "runBlocking" means that the thread that runs it (in this case — the main thread) gets blocked for the duration of the call, until all the coroutines inside runBlocking { ... } complete their execution.
    * launch 
### Coroutine context
### Suspend function
### Dispatchers
### Continuation
 

#### Quiz:
* is it possible to create a new scope without starting a new coroutine. 
  Ans: **coroutineScope**