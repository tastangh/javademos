# Java Demos

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00)
![CI](https://github.com/tastangh/javademos/actions/workflows/ci.yml/badge.svg)
![Modules](https://img.shields.io/badge/Modules-43-005A9C)
![License](https://img.shields.io/badge/License-Unlicensed-lightgrey)

A structured collection of 43 standalone Core Java and Object-Oriented Programming (OOP) exercises. Each directory is an independent `src/` module covering Java fundamentals, algorithmic exercises, OOP design principles, collections, generics, exception handling, file I/O, and multithreading.

## Topic Map

```mermaid
flowchart LR
    A["Fundamentals & Algorithms<br/>18 modules"] --> B["OOP & Design Patterns<br/>13 modules"]
    B --> C["Collections & Generics<br/>6 modules"]
    C --> D["Exceptions, I/O, Threads & JDBC<br/>6 modules"]
```

## Module Catalog

### Fundamentals & Control Flow

| Module | Core Concepts Demonstrated | Key Classes / Entry Point |
| :--- | :--- | :--- |
| [`javaHelloWord`](javaHelloWord/) | Standard output (`System.out.println`), statement termination | `Main` |
| [`variables`](variables/) | Variable declaration, integer/string concatenation | `Main` |
| [`datatypes`](datatypes/) | Primitive data types (`int`, `double`, `char`, `boolean`) | `Main` |
| [`conditionals`](conditionals/) | `if` / `else if` / `else` branching | `Main` |
| [`recapDemo1`](recapDemo1/) | Finding the largest of three numbers | `Main` |
| [`whiledemo`](whiledemo/) | `for`, `while`, and `do-while` loop constructs | `Main` |
| [`arraysDemo`](arraysDemo/) | 1D arrays, indexing, and enhanced `for-each` iteration | `Main` |
| [`multiDimensionalArrayDemo`](multiDimensionalArrayDemo/) | 2D string array traversal with nested loops | `Main` |
| [`stringsDemo`](stringsDemo/) | `length`, `charAt`, `concat`, `startsWith`, `endsWith`, `getChars`, `indexOf` | `Main` |
| [`stringsDemo2`](stringsDemo2/) | `replace`, `substring`, `split`, `toLowerCase`, `toUpperCase`, `trim` | `Main` |
| [`methods`](methods/) | Method decomposition and `void` helper methods | `Main` |
| [`methods2`](methods2/) | Parameterized methods, return values, and varargs (`int...`) | `Main` |
| [`packagesDemo`](packagesDemo/) | Custom packages (`matematik`), `import`, and `Scanner` input | `Main`, `matematik.DortIslem`, `matematik.Logaritma` |

### Algorithmic Exercises

| Module | Core Concepts Demonstrated | Key Classes / Entry Point |
| :--- | :--- | :--- |
| [`asalSayi`](asalSayi/) | Prime number check using modulo and loop early exit | `Main` |
| [`kalinSes`](kalinSes/) | `switch` statement for Turkish vowel classification | `Main` |
| [`mukemmelSayi`](mukemmelSayi/) | Perfect number check via divisor summation | `Main` |
| [`arkadasSayilar`](arkadasSayilar/) | Amicable numbers check between two integers | `Main` |
| [`sayiBulma`](sayiBulma/) | Linear search in an integer array | `Main` |

### Object-Oriented Programming & Design Patterns

| Module | Core Concepts Demonstrated | Key Classes / Entry Point |
| :--- | :--- | :--- |
| [`classes`](classes/) | Class instantiation, reference vs. value semantics | `Main`, `CustomerManager` |
| [`classesWithAttributes`](classesWithAttributes/) | Encapsulation, getters/setters, constructors | `Main`, `Product`, `ProductManager` |
| [`recapDemoClasses`](recapDemoClasses/) | Arithmetic operations encapsulated in a class | `Main`, `DortIslem` |
| [`methodOverloading`](methodOverloading/) | Compile-time polymorphism via method overloading | `Main`, `DortIslem` |
| [`inheritance`](inheritance/) | Class inheritance (`extends`) across entity and manager hierarchies | `Main`, `Person`, `Customer`, `Employee`, `PersonManager` |
| [`inheritanceDemo`](inheritanceDemo/) | Polymorphic base-type parameter passing | `Main`, `BaseKrediManager`, `KrediUI` |
| [`overriding`](overriding/) | Method overriding and `final` method behavior | `Main`, `BaseKrediManager`, `OgrenciKrediManager` |
| [`polymorphismDemo`](polymorphismDemo/) | Runtime polymorphism and logger injection | `Main`, `BaseLogger`, `CustomerManager` |
| [`abstractClasses`](abstractClasses/) | Abstract classes, abstract methods, and `final` concrete methods | `Main`, `GameCalculator`, `KidsGameCalculator` |
| [`abstractDemo`](abstractDemo/) | Strategy-style database manager abstraction | `Main`, `BaseDatabaseManager`, `CustomerManager` |
| [`interfaces`](interfaces/) | Interface contracts, multiple interface implementation, DAL abstraction | `Main`, `ICustomerDal`, `IRepository`, `MySqlCustomerDal` |
| [`interfaceDemo`](interfaceDemo/) | Interface Segregation Principle (`IWorkable`, `IEatable`, `IPayable`) | `Main`, `Worker`, `OutsourceWorker`, `RobotWorker` |
| [`staticDemo`](staticDemo/) | `static` methods, static initializer blocks, static inner classes | `Main`, `ProductValidator`, `DatabaseHelper` |

### Collections & Generics

| Module | Core Concepts Demonstrated | Key Classes / Entry Point |
| :--- | :--- | :--- |
| [`arraylistDemo`](arraylistDemo/) | Raw `ArrayList` add, get, set, remove, and clear operations | `Main` |
| [`arrayListTypedDemo`](arrayListTypedDemo/) | Type-safe `ArrayList<String>` and `Collections.sort` | `Main` |
| [`arrayListWithClass`](arrayListWithClass/) | `ArrayList<Customer>` storing custom domain objects | `Main`, `Customer` |
| [`hashMapDemo`](hashMapDemo/) | `HashMap<String, String>` key-value insertion, lookup, and iteration | `Main` |
| [`generics`](generics/) | Custom generic class `MyList<T>` | `Main`, `MyList<T>`, `Customer` |
| [`repositoryDemo`](repositoryDemo/) | Generic repository pattern with bounded type parameters (`<T extends IEntitiy>`) | `Main`, `IEntityRepository<T>`, `CustomerDal`, `ProductDal`, `Validator` |

### Exception Handling, File I/O, Concurrency & JDBC

| Module | Core Concepts Demonstrated | Key Classes / Entry Point |
| :--- | :--- | :--- |
| [`exceptionHandling`](exceptionHandling/) | `try` / `catch` / `finally` and multi-exception handling | `Main` |
| [`throwDemo`](throwDemo/) | Custom checked exception (`extends Exception`) and `throw` / `throws` | `Main`, `AccountManager`, `BalanceInsufficentException` |
| [`readingFileDemo`](readingFileDemo/) | `BufferedReader` and `FileReader` with `finally` cleanup | `Main`, [`sayilar.txt`](readingFileDemo/src/sayilar.txt) |
| [`workingWithFiles`](workingWithFiles/) | `File` creation/metadata, `Scanner` reading, `BufferedWriter` appending | `Main`, [`students.txt`](files/students.txt) |
| [`threadingDemo1`](threadingDemo1/) | Concurrent execution using `Runnable` and `Thread` | `Main`, `KronometreThread` |
| [`jdbcIntro`](jdbcIntro/) | Minimal JDBC architecture placeholder (`main` stub) | `Main` |

## How to Compile & Run

All 43 modules compile with standard `javac` (JDK 17+ verified). From the repository root:

```bash
# Compile any module into a temporary build directory
javac -encoding UTF-8 -d /tmp/build classesWithAttributes/src/*.java

# Run its Main entry point
java -cp /tmp/build Main
```

For modules with nested packages (`packagesDemo`):

```bash
javac -encoding UTF-8 -d /tmp/build packagesDemo/src/matematik/*.java packagesDemo/src/Main.java
java -cp /tmp/build Main
```

You can also open any module directory as a standalone Java project in IntelliJ IDEA (point the project SDK to JDK 17+ and mark `src/` as Sources Root).

## Known Notes & Limitations

- **Language & Identifiers:** Class names, comments, and console outputs in several exercises use Turkish identifiers (e.g., `DortIslem`, `asalSayi`, `KrediUI`).
- **Hardcoded Windows Paths in File I/O Demos:** [`readingFileDemo/src/Main.java`](readingFileDemo/src/Main.java) references `"C:\\javademos\\readingFileDemo\\src\\sayilar.txt"` and [`workingWithFiles/src/Main.java`](workingWithFiles/src/Main.java) references `"C:\\javademos\\files\\students.txt"`. Update these paths (or run from the corresponding Windows path) when executing those two demos locally.
- **JDBC Stub:** [`jdbcIntro/src/Main.java`](jdbcIntro/src/Main.java) contains only an architectural comment placeholder and an empty `main` method; no external JDBC driver is required to compile it.

## License

No `LICENSE` file is currently present in this repository. All rights remain with the author unless an open-source license (such as MIT) is added.
