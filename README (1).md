# SORT // VISUALIZER
### 15 Sorting Algorithms - Python Single-File Web App

```

** - two commands:**
```powershell
cd C:\Users\\Downloads
python sort_visualizer.py
```

> Change `` to your actual Windows username.
> Change `Downloads` to wherever you saved the file.

---

## HOW TO RUN

```
Step 1 - open PowerShell (search it in Start Menu)

Step 2 - navigate to the folder with the file:
    cd C:\Users\YOUR_NAME\Downloads

Step 3 - run it:
    python sort_visualizer.py

Step 4 - browser opens automatically at http://127.0.0.1:8765

Step 5 - press Ctrl+C in PowerShell to stop the server
```

**Requirements:** Python 3.9 or higher, no extra installs needed.

Check your version:
```powershell
python --version
```

---

## ALGORITHMS INCLUDED (15 total)

### Production / Real-world (fastest and most accurate)

| Algorithm | Best | Average | Worst | Used In |
|-----------|------|---------|-------|---------|
| **Tim Sort** | O(n) | O(n log n) | O(n log n) | Python `sorted()`, Java, Android |
| **Intro Sort** | O(n log n) | O(n log n) | O(n log n) | C++ `std::sort`, .NET |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | Stable sort, linked lists |
| Quick Sort | O(n log n) | O(n log n) | O(n^2) | General purpose, in-place |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | Priority queues |

### Improved Classics

| Algorithm | Notes |
|-----------|-------|
| Shell Sort | Uses Ciura gap sequence for best performance |
| Comb Sort | Shrink factor 1.3 - much faster than bubble |
| Cocktail Shaker | Bidirectional bubble - better on nearly-sorted data |
| Counting Sort | O(n+k) - fastest for integers with small range |
| Radix Sort | O(nk) - beats O(n log n) for integer keys |

### Educational Only

| Algorithm | Notes |
|-----------|-------|
| Bubble Sort | Too slow for real use - teaching only |
| Selection Sort | Minimal swaps but too many comparisons |
| Insertion Sort | Good for small arrays - used inside Tim and Intro Sort |
| Cycle Sort | Minimises write count - useful for flash memory |
| Bogo Sort | Random shuffle until sorted - DO NOT USE |

---

## WHEN TO USE WHICH

- **Unknown data, general purpose** - Tim Sort (it adapts automatically)
- **Need in-place + guaranteed fast worst-case** - Intro Sort
- **Need stable sort** - Merge Sort or Tim Sort
- **Integers with known small range** - Counting Sort or Radix Sort
- **Flash/EEPROM - minimise writes** - Cycle Sort
- **Nearly sorted data** - Insertion Sort or Tim Sort
- **Just learning** - start with Bubble, then Insertion, then Merge, then Quick

---

## CONTROLS

| Control | Action |
|---------|--------|
| Click algorithm button | Select algorithm |
| SPACE | Start sort / Stop sort |
| R | Generate new random array |
| Size slider | Change array size (10-150 bars) |
| Speed slider | Control animation speed |
| NEW button | Generate new array |
| SORT button | Start sorting |
| STOP button | Stop mid-sort |

---

## APP TABS

- **Visualizer** - animated canvas with stats, complexity info, color-coded bars
- **Speed Comparison** - visual bar charts comparing all algorithms
- **Python Code** - clean snake_case implementation of every algorithm

---

## FILE STRUCTURE

This is intentionally a single file. The Python script embeds the
entire HTML/CSS/JavaScript as a string and serves it via Python's
built-in `http.server` module. No external libraries needed.

```
sort_visualizer.py        <- the only file you need
README.md                 <- this file
```

---

## CODING STANDARDS REFERENCE

The Python code in this project follows these rules:

| Thing | Convention | Example |
|-------|-----------|---------|
| Variables | snake_case | `array_size`, `comparison_count` |
| Functions | snake_case verb+noun | `run_bubble_sort()`, `generate_random_array()` |
| Classes | PascalCase | `SortVisualizerHandler` |
| Constants | UPPER_SNAKE_CASE | `PORT`, `MIN_RUN`, `CIURA_GAPS` |
| Python files | snake_case.py | `sort_visualizer.py` |
| Git repo | kebab-case | `sort-visualizer` |
| HTML/CSS | kebab-case | `.sort-visualizer`, `#btn-start` |
| JS variables | camelCase | `selectedAlgo`, `arraySize` |

---

MIT License - free to use, modify, and share.
