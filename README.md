# Train Consist Management Application

A comprehensive console-based Java application that demonstrates advanced usage of the **Java Collections Framework**, **Java Streams API**, **Regex Pattern Matching**, **Custom Exception Handling**, and core **Search & Sort Algorithms**. The project is structured progressively through 20 detailed Use Cases (UCs) to showcase robust software design principles.

---

## 🚀 Key Features

The application simulates a Train Consist Management System to manage passenger and cargo bogies:
- **Collections Mastery**: Leverages Lists, Sets, Linked Lists, Linked Hash Sets, and Maps to optimize bogie organization.
- **Streams API & Functional Programming**: Employs filter, map, reduce, and grouping operations for statistical analytics.
- **Regex & Validation**: Automates validation for train and cargo identification codes.
- **Robust Exception Handling**: Custom fail-fast exceptions (`InvalidCapacityException`, `CargoSafetyException`) prevent illegal states.
- **Sorting & Searching Algorithms**: Custom Bubble Sort, `Arrays.sort()`, Linear Search, and Binary Search implementations.

---

## 🛠️ Tech Stack & Requirements

| Component | Technology | Description |
|---|---|---|
| **Language** | Java 8+ | Uses lambda expressions, Streams API, and modern language features |
| **Paradigm** | Object-Oriented / Functional | Enum-driven structures, encapsulation, and functional pipelines |
| **Compiler** | Plain Java Compiler (`javac`) | Pure Java project structure with no heavy external build frameworks |

---

## 🧭 Project Roadmap & Use Cases

The repository contains 20 progressive Use Cases that build upon one another:

### Phase 1: Java Collections & Structuring (UC1 - UC7)
- **UC1: Train Consist Summary**: Initialize a basic train consist and print its summary.
- **UC2: Passenger Bogie List**: Manage passenger bogies dynamically using `ArrayList`.
- **UC3: Unique Bogie IDs**: Implement duplicates prevention using `Set` and `HashSet`.
- **UC4: Ordered Bogies**: Maintain structured ordering and perform list traversal with `LinkedList`.
- **UC5: Insertion-Ordered Bogies**: Preserve insertion order using `LinkedHashSet`.
- **UC6: Bogie-to-Capacity Map**: Fast lookup tables mapping Bogie IDs to capacities using `HashMap`.
- **UC7: Comparator Sorting**: Sort passenger/cargo bogies dynamically using custom `Comparator` objects.

### Phase 2: Streams & Functional Analytics (UC8 - UC10)
- **UC8: Streams Filtering**: Filter passenger bogies using the Java Streams API.
- **UC9: Bogie Grouping**: Group bogies by type (e.g. Passenger vs. Goods) using `Collectors.groupingBy`.
- **UC10: Capacity Reduction**: Summarize aggregate seating capacity utilizing `Stream.reduce`.

### Phase 3: Validation, Safety & Exceptions (UC11 - UC15)
- **UC11: Regex Validation**: Formulate regular expressions to validate Train IDs and cargo container formats.
- **UC12: Compliance Verification**: Verify safety compliance checks for hazardous cargo types.
- **UC13: Performance Benchmarking**: Benchmark execution latency differences between loop-based traversals vs. Stream pipelines.
- **UC14: Capacity Exceptions**: Throw custom `InvalidCapacityException` for bogies with non-positive capacities.
- **UC15: Transactional Assignments**: Implement transactional cargo assignment using try-catch-finally block to handle `CargoSafetyException`.

### Phase 4: Algorithms & Searches (UC16 - UC20)
- **UC16: Custom Bubble Sort**: Implement a bubble sort algorithm to sort bogie lists manually.
- **UC17: Library Sorting**: Use standard library sorting algorithms (`Arrays.sort()`) for name arrays.
- **UC18: Linear Search**: Seek bogie records using a basic linear search algorithm.
- **UC19: Binary Search**: Optimize search performance using a binary search algorithm on sorted bogie arrays.
- **UC20: Fail-Fast Search**: Secure search operations with fail-fast exception handling when searching empty trains.

---

## 📁 Package & Directory Structure

```
TrainConsistManagement/
└── src/
    └── main/
        ├── TrainConsistManagementApp.java         # Main executable class
        ├── exception/
        │   ├── CargoSafetyException.java          # Custom runtime safety exception
        │   └── InvalidCapacityException.java      # Custom checked capacity exception
        ├── model/
        │   ├── Bogie.java                         # Base Bogie entity
        │   ├── GoodsBogie.java                    # Goods Bogie entity
        │   └── PassengerBogie.java                # Passenger Bogie entity
        └── service/
            └── CargoAssignmentService.java       # Safety compliance service
```

---

## 🌿 Git Branch & PR History

The project follows a professional **Git Flow branching model**:
- `main`: The clean production-ready branch containing the initial template.
- `dev`: The primary integration branch containing all use case implementations merged via Pull Requests.
- `feature/UC1` to `feature/UC20`: Individual isolation branches for code development.

To view the commit graph, run:
```bash
git log --graph --oneline --all
```

---

## 🚀 Getting Started

### Compile & Run
To compile all Java classes from the root directory:
```bash
javac -d bin TrainConsistManagement/src/main/**/*.java TrainConsistManagement/src/main/*.java
```

To run the application:
```bash
java -cp bin main.TrainConsistManagementApp
```