# Student Record System

A command-line student records manager written in C. It stores each student as a fixed-size binary record in a file and supports add, list, search and delete, with no database and no library beyond the C standard library.

![C](https://img.shields.io/badge/C-C99-A8B9CC?logo=c&logoColor=black)
![Standard library only](https://img.shields.io/badge/dependencies-none-2b6cb0)

## What it does

| Menu option | What happens |
|---|---|
| 1. Enter record | reads roll number, name (with `fgets`, so spaces are allowed) and marks in Maths, English and Computer, then appends the record to `class.txt` |
| 2. Print all records | reads the file record by record and prints each one |
| 3. Search record | finds a student by name or by roll number |
| 4. Delete record | removes a student by name or by roll number |
| 5. Delete all records | empties the file |
| 6. Exit | quits |

## How it works

The program works directly with memory and files instead of hiding them behind a database.

- **Structs as records.** A student is a `struct` with an `int` roll number, a `char[20]` name and a nested `struct marks`. The marks struct is embedded, not pointed to: an early version kept a pointer to it, and `fwrite` then wrote the pointer's address instead of the marks. Embedding the struct fixed that, and the comment in the code records why.
- **Binary file I/O.** Records go to disk with `fwrite(record, sizeof(stu), 1, fp)` and come back with `fread` in a loop until it returns less than one record. Every record has the same size, so the file is a flat array of structs; `fseek` rewinds it before a full read.
- **Manual memory.** Each record is allocated with `calloc` (zeroed, so the unused bytes of the name are clean on disk) and released with `free` after use.
- **Safe delete.** C has no "delete from the middle of a file". The program copies every record except the one being deleted into `temp.txt`, then `remove`s the original and `rename`s the temporary file into its place.

## Build and run

```bash
gcc -Wall -o student_records student_records.c
./student_records
```

It compiles with `gcc -Wall` without warnings. Records are saved in `class.txt` in the working folder.

## Limits

Names longer than 19 characters are cut off, and the file is written in the machine's own struct layout, so a `class.txt` made on one compiler or platform may not read correctly on another. Input is read with `scanf`, so typing letters where a number is expected confuses the menu.

---

Built by [Kshitiz Saxena](https://kshitizsaxena.dev) in the first year of B.Tech.
