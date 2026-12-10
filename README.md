## 1. What is the difference between `val` and `var`?
* **`val`** declares a read-only (immutable) reference—once assigned, it cannot be reassigned to point to another object (similar to `final` in Java).
* **`var`** declares a mutable reference that can be reassigned multiple times.
* Note that `val` protects the **reference** itself, not the internal state of a mutable object it points to (e.g., adding items to a `val list = mutableListOf(1)` is still allowed).

---

## 2. What is an extension function?
An extension function lets you add new functionality (methods) to an existing class without inheriting from it or modifying its source code. It is resolved statically at compile time and declared by prefixing the function name with a receiver type:
```kotlin
fun String.shout() = uppercase() + "!"
```

---

## 3. Why are Kotlin classes `final` by default?
Kotlin follows Joshua Bloch's *Effective Java* principle: *"Design and document for inheritance or else prohibit it."* Making classes and methods `final` by default prevents the **fragile base class problem**, where unintended subclass overrides break superclass invariants. To allow inheritance, a class must be explicitly marked with the `open` keyword.

---

## 4. What does Android Studio bundle in one workspace?
Android Studio bundles a code editor (IntelliJ IDEA-based with Kotlin/Java support), the Gradle build system, a visual UI layout and Compose preview designer, Android device emulators, Logcat and performance profilers, debugging tools, and APK/App Bundle analyzers in one integrated IDE.

---

## 5. What is version control?
Version control (such as Git) is a system that tracks and records changes to source code over time. It allows developers to revert to previous versions, create isolated branches for features or bug fixes, collaborate concurrently without overwriting each other's work, and maintain a complete history of who changed what and why.

---

## 6. What is a merge conflict and when does it happen?
A merge conflict occurs when Git cannot automatically combine changes from two branches because both branches modified the **exact same lines of the same file** differently, or one branch deleted a file that the other branch modified. The developer must manually choose which changes to keep before completing the merge.

---

## 7. What is the difference between a reviewer and an assignee on a pull request?
* **Assignee:** The person responsible for owning, driving, and completing the pull request (fixing CI issues, addressing feedback, and merging it—usually the author).
* **Reviewer:** A teammate asked to inspect the code, check for bugs or architectural issues, leave comments, and approve or request changes.

---

## 8. List the Activity lifecycle callbacks.
The seven core Activity lifecycle callbacks in order are:
1. `onCreate()`
2. `onStart()`
3. `onResume()` *(Activity is running and visible in the foreground)*
4. `onPause()`
5. `onStop()`
6. `onDestroy()`
* Plus **`onRestart()`**, which runs when a stopped Activity is navigated back to before `onStart()`.

---

## 9. What is Material Design 3?
Material Design 3 (**Material You**) is Google's latest open-source design system for Android and cross-platform apps. It introduces dynamic color theming (extracting palettes from the user's wallpaper), updated UI components (`NavigationBar`, `FilledTonalButton`, cards, typography, shapes), and built-in support for accessibility and adaptive layouts.

---

## 10. What is `WindowSizeClass`?
`WindowSizeClass` is a Jetpack API that categorizes the available screen viewport width and height into standardized breakpoints—**Compact**, **Medium**, and **Expanded**—so apps can adapt layouts cleanly across phones, foldables, tablets, and desktops without checking raw pixel dimensions or device types.

---

## 11. What is the difference between `remember` and `rememberSaveable`?
* **`remember`** stores an object in Composition memory across recompositions, but loses that state when the `Activity` or process is recreated (e.g., on screen rotation or dark-mode toggle).
* **`rememberSaveable`** saves state into a `Bundle` (via `SavedStateHandle` / `onSaveInstanceState`), allowing it to survive configuration changes and system-initiated process death.

---

## 12. What is unidirectional data flow?
Unidirectional Data Flow (UDF) is a design pattern where **state flows down** from a state holder (like a `ViewModel`) to the UI, while **user events flow up** from the UI to the state holder to update that state. This creates a single source of truth, predictable state updates, and easier debugging and testing.

---

## 13. Name the four UI architectural patterns we covered.
1. **MVC** (Model-View-Controller)
2. **MVP** (Model-View-Presenter)
3. **MVVM** (Model-View-ViewModel)
4. **MVI** (Model-View-Intent)

---

## 14. What are the layers in clean architecture?
Clean Architecture divides an app into three concentric layers:
1. **Presentation Layer:** UI (Jetpack Compose) and `ViewModel`s.
2. **Domain Layer:** Business logic, Use Cases, pure Kotlin models, and Repository interfaces.
3. **Data Layer:** Repository implementations, Retrofit APIs, Room databases, and mappers.
* All source-code dependencies point strictly **inward** toward the Domain layer.

---

## 15. Name the three phases of a Compose frame.
To render a frame, Jetpack Compose executes three phases in order:
1. **Composition:** *What* UI to show — executes composable functions and builds the UI tree.
2. **Layout:** *Where* to place UI — measures and positions every node.
3. **Drawing:** *How* to render it — draws pixels onto the `Canvas`.

---

## 16. What does `inline` do?
The `inline` modifier instructs the Kotlin compiler to copy the bytecode of a higher-order function and its lambda arguments directly into the call site at compile time. This eliminates runtime overhead from allocating anonymous `Function` objects and extra stack frames (and also enables non-local returns and `reified` type parameters).

---

## 17. What is a `sealed class` or `sealed interface`?
A `sealed class` or `sealed interface` defines a restricted class hierarchy where all direct subclasses are known at compile time (declared within the same package/module). This allows the compiler to verify exhaustiveness in `when` expressions without needing an `else` branch, making it ideal for modeling finite UI states or API results.

---

## 18. What is a side effect in Compose?
A side effect in Compose is any change to app state or interaction with the outside world that escapes the scope of a composable function (such as logging, starting a coroutine, registering a lifecycle listener, or updating a non-Compose object). Because composables can re-execute frequently and in any order, side effects must be managed through Effect APIs like `LaunchedEffect` or `DisposableEffect`.

---

## 19. What is `DisposableEffect` and what is `onDispose` for?
`DisposableEffect` is a Compose side-effect API used for effects that require cleanup when keys change or when the composable leaves the Composition. The mandatory `onDispose { ... }` block runs at that exact cleanup point to release resources—such as unregistering broadcast receivers, lifecycle observers, or callbacks—preventing memory leaks.

---

## 20. What are the types of Android permissions?
Android categorizes permissions into three main types:
1. **Normal permissions:** Low-risk permissions granted automatically at install time (e.g., `INTERNET`, `VIBRATE`).
2. **Runtime / Dangerous permissions:** Access sensitive user data or hardware, requiring explicit user approval at runtime (e.g., `CAMERA`, `ACCESS_FINE_LOCATION`).
3. **Special permissions:** Granted via dedicated system Settings screens (e.g., `SYSTEM_ALERT_WINDOW`).

---

## 21. Where are permissions declared?
All permissions that an app may request must be declared inside the `AndroidManifest.xml` file using the `<uses-permission android:name="..." />` tag.

---

## 22. What is a coroutine?
A coroutine is a lightweight, suspendable computation unit in Kotlin used for asynchronous and concurrent programming. Unlike OS threads, thousands of coroutines can run on a small pool of threads because suspending a coroutine pauses its execution without blocking the underlying thread.

---

## 23. Name the main dispatchers.
1. **`Dispatchers.Main`** — UI thread for updating views and Compose state.
2. **`Dispatchers.IO`** — Offloads blocking disk, database, and network I/O operations.
3. **`Dispatchers.Default`** — Optimized for CPU-intensive work like sorting large lists or JSON parsing.
4. **`Dispatchers.Unconfined`** — Starts in the caller thread without confining execution to a specific thread.

---

## 24. What is Retrofit?
Retrofit is a type-safe HTTP client library for Android and JVM developed by Square. It turns a REST API into a Kotlin interface using annotations (`@GET`, `@POST`, `@Path`, `@Query`, `@Body`) and automatically serializes/deserializes JSON payloads using converters like Gson, Moshi, or Kotlinx Serialization.

---

## 25. What is OkHttp and how does it relate to Retrofit?
OkHttp is an efficient low-level HTTP/HTTP2 client that handles socket connections, connection pooling, caching, timeouts, and interceptors (such as logging or adding Auth headers). **Retrofit is built on top of OkHttp**—Retrofit defines high-level API interfaces and serialization, while delegating actual network execution to an underlying `OkHttpClient`.

---

## 26. What is Room?
Room is an official Android Jetpack persistence library that provides an abstraction layer over SQLite. It validates SQL queries at compile time, maps database rows directly to Kotlin data classes (`@Entity`), exposes reactive queries via `Flow` or `suspend` functions in `@Dao` interfaces, and simplifies database migrations.

---

## 27. What is a `TypeConverter`?
A `TypeConverter` in Room is a pair of methods annotated with `@TypeConverter` that tells Room how to convert a custom or complex Kotlin type (such as `Date`, `LocalDate`, `UUID`, or `List<String>`) into a primitive SQLite-supported type (like `Long` or `String`) when saving, and back again when reading.

---

## 28. What is dependency injection?
Dependency Injection (DI) is a design pattern in which an object receives its required dependencies from an external source (such as constructor parameters) rather than instantiating them internally. This promotes loose coupling, reusability, and easy testing by allowing real implementations to be swapped with fakes or mocks.

---

## 29. What does `@HiltAndroidApp` do?
`@HiltAndroidApp` is placed on the `Application` subclass to trigger Hilt's compile-time code generation. It generates the top-level application-scoped dependency injection container (`SingletonComponent`) that serves as the parent container for the entire Android app.

---

## 30. How would you provide Room database and DAO with Hilt?
Create a Hilt `@Module` installed in `SingletonComponent::class` with two `@Provides` functions: one annotated with `@Singleton` that builds and returns the `AppDatabase` using `Room.databaseBuilder(...)`, and a second function taking `AppDatabase` as a parameter that returns `database.todoDao()`.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): AppDatabase =
        Room.databaseBuilder(context, AppDatabase::class.java, "app.db").build()

    @Provides
    fun provideTodoDao(database: AppDatabase): TodoDao =
        database.todoDao()
}
```
