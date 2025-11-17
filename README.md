## BHash — A Simple Experimental Hash Function in C++

This project implements **BHash**, an experimental 64-bit hash function written in C++. It computes a hash value for a given input string using character codes, positional weighting, and iterative table transformations.

### Features
- Pure C++ implementation  
- Uses a 512-entry `uint64_t` table for internal mixing  
- Position-dependent hashing logic  
- Simple command-line usage  

### How It Works
For each character in the input:
1. `Tableau(letter, pos)` initializes a 512-slot table.  
2. Each slot is updated using the formula `(letter * pos) + 4` inside a nested loop.  
3. All table values are summed to produce a 64-bit number.  
4. These values are accumulated across all characters to form the final hash.

### Build & Run
```bash
g++ -O2 main.cpp -o bhash
./bhash "your text here"
