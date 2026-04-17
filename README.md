# Set Class Implementation Using `std::set` (Lab 5) – C++ Console Application

This project implements a Set class using the C++ Standard Library container `std::set`. It represents the object‑oriented evolution of the previous laboratory works, wrapping all set operations into a clean class interface with constructors, methods, and proper encapsulation. **Iterators** are used for all traversals, and `std::set` methods (`insert`, `clear`, `size`, etc.) are maximised as required by the assignment.

The program generates two sets according to **Variant 25**:

- **Set A** – even numbers.
- **Set B** – numbers divisible by 6.

All elements are two‑digit integers (10–99), and the cardinality of each set varies randomly between 6 and 9 elements per run.

---

## ✨ Features

The `Set` class provides 14 methods covering creation, inspection, and set‑theoretic operations:

| Method | Description |
|--------|-------------|
| `Set()` | Default constructor – creates an empty set (F1). |
| `Set(n, min, max, type)` | Constructor that generates a set of `n` random numbers satisfying the condition for `'A'` (even) or `'B'` (multiple of 6) (F5). |
| `~Set()` | Destructor – frees all memory (F8). |
| `F2()` | Checks whether the set is empty (`std::set::empty`). |
| `F3(value)` | Tests if a given value belongs to the set (`std::set::find` with iterators). |
| `F4(value)` | Inserts a new element. Returns `true` if the element was added (no duplicates). |
| `F6()` | Returns the cardinality (size) of the set (`std::set::size`). |
| `F7(delimiter)` | Returns a string representation with a user‑defined delimiter (iterators). |
| `F8()` | Explicitly clears the set and frees memory (`std::set::clear`). |
| `F9(other)` | Checks whether the current set is a subset of `other` (iterators). |
| `F10(other)` | Tests whether two sets are equal (uses `std::set::operator==`). |
| `F11(other)` | Returns a new set that is the **union** of the current set and `other` (insertion of all elements). |
| `F12(other)` | Returns a new set that is the **intersection** of the current set and `other`. |
| `F13(other)` | Returns a new set that is the **difference** (current − `other`). |
| `F14(other)` | Returns a new set that is the **symmetric difference** of the two sets (implemented as `(A ∪ B) − (A ∩ B)`). |

All methods are implemented in a single header + source pair, and they are thoroughly tested in the main program.

---

## 🧩 Variant 25 (as assigned)

| Set | Condition | Example elements |
|-----|-----------|------------------|
| **A** | Even numbers | 10, 12, 14, … 98 |
| **B** | Multiples of 6 | 12, 18, 24, … 96 |

- **Range:** [10, 99]  
- **Cardinality:** 6 … 9 (randomly chosen at each run)  
- **Generation:** The parameterised constructor ensures that the requested number of distinct elements is created, even if the theoretical maximum is smaller.

---

## 🛠️ Requirements

- C++ compiler with **C++11** support (or later)  
- Windows SDK (for `windows.h` – used only to set console output to UTF‑8)  
- Standard C++ Library (STL)  

The project is platform‑independent except for the UTF‑8 console setup; on Linux/macOS you can simply remove or comment out the `SetConsoleOutputCP` calls.

---

## 📂 File Structure

```
dsd_lab5.slnx                      # Visual Studio solution file
README.md                            # This file
dsd_lab5/                            # Project folder
├── dsd_lab5.vcxproj                 # Visual Studio project file
├── dsd_lab5.vcxproj.filters         # Project filters (file grouping)
├── Set_Cont_Set_Chernetsov.cpp      # Main program – tests all methods
├── SetLab5_Chernetsov.h             # Header – Set class declaration
└── SetLab5_Chernetsov.cpp           # Implementation of all Set methods
```

---

## 🚀 Building and Running

### Using `g++` (MinGW, Linux, or macOS)

```bash
g++ -o set_lab5 dsd_lab5/Set_Cont_Set_Chernetsov.cpp dsd_lab5/SetLab5_Chernetsov.cpp -std=c++11
./set_lab5
```

### Using Visual Studio

Open the solution file `dsd_lab5.slnx`.  
Build the solution (`Ctrl+Shift+B`).  
Run (`F5`).

> **⚠️ On non‑Windows systems**, comment out the three lines containing `SetConsoleOutputCP` and `setlocale` in `Set_Cont_Set_Chernetsov.cpp` to avoid compilation errors.

---

## 📊 Example Output

```
Лабораторная работа №5
Вариант 25: А - чётные числа, В - кратные 6
Мощность множеств: 7

Создано множество А: 10 22 34 46 58 70 82
Мощность А: 7
Создано множество В: 12 24 36 48 60 72 84
Мощность В: 7

F9: A является подмножеством B? Нет
F9: A является подмножеством A? Да

F10: A равно B? Нет
F10: A равно A? Да

F11: Объединение А и В: 10 12 22 24 34 36 46 48 58 60 70 72 82 84
Мощность объединения: 14

F12: Пересечение А и В: 
Мощность пересечения: 0

F13: Разность A - B: 10 22 34 46 58 70 82
Мощность A - B: 7
F13: Разность B - A: 12 24 36 48 60 72 84
Мощность B - A: 7

F14: Симметрическая разность A ∆ B: 10 12 22 24 34 36 46 48 58 60 70 72 82 84
Мощность симметрической разности: 14

Все множества очищены (F8).
```

*Note: Actual numbers will differ due to randomness.*

---

## 📝 Implementation Notes

- **Object‑oriented design** – all operations are encapsulated in a proper C++ class.  
- **RAII principle** – the constructor acquires resources, the destructor releases them automatically.  
- **Use of `std::set`** – the class stores elements in `std::set<int>`.  
- **Iterators** – all traversal (membership test, string building, subset checks, union/intersection/difference construction) uses `std::set<int>::const_iterator`.  
- **Set methods** – `insert` for adding elements (automatically avoids duplicates), `clear` for destruction, `size` for cardinality, `find` for membership.  
- **Const correctness** – methods that do not modify the object are marked `const`.  
- **Efficiency** – `std::set` operations are logarithmic in size; for small sets performance is excellent.  
- **Subset test** – `F9` returns `true` for an empty set (empty set is a subset of any set).  
- **Union/intersection/difference** – they return new `Set` objects; the original sets remain unchanged.  
- **Symmetric difference** – implemented as `(A ∪ B) − (A ∩ B)` using previously defined methods, exactly as required.

---

## 👤 Author

**Aleksandr Chernetsov**  
Group: 24VP1  
Laboratory work for the course *Programming of Dynamic Data Structures*.

---

## 📄 License

This project is created for educational purposes. Free use, modification, and distribution are permitted with attribution.
