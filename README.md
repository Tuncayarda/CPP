# CPP

Solutions for 42 School's C++ Modules 00 through 04, covering core object-oriented programming in C++98.

These are 42 school projects: a sequence of small, standalone exercises. Each exercise focuses on a single C++ concept, starting with basic I/O and class encapsulation and progressing through memory management, operator overloading on fixed-point numbers, inheritance, and runtime polymorphism.

## Modules and Exercises

| Module | Exercise | Binary | What It Implements | Concepts Practised |
| --- | --- | --- | --- | --- |
| `cpp00` | `ex00` | `megaphone` | Uppercases all CLI arguments, or prints a default feedback message when given none. | `std::cout`, `std::toupper`, CLI arguments |
| `cpp00` | `ex01` | `PhoneBook` | Interactive CLI phonebook (`ADD`, `SEARCH [index]`, `EXIT`) storing up to 8 `Contact` entries with 10-character column truncation and digit-only phone validation. | Classes, encapsulation, `std::string`, `std::getline`, `std::istringstream`, `std::setw` |
| `cpp00` | `ex02` | `Bank` | `Account` class implementation (`Account.cpp`) tracking per-account and global balances, deposits, withdrawals, and `YYYYMMDD_HHMMSS` timestamps against `tests.cpp`. | `static` members, `const` methods, constructors/destructors, `<ctime>` |
| `cpp01` | `ex00` | `zombie` | `Zombie` class demonstrating heap allocation (`newZombie`) vs. stack allocation (`randomChump`) and destructor order. | Stack vs. heap allocation, `new` / `delete`, object lifetime |
| `cpp01` | `ex01` | `zombie` | `zombieHorde(N, name)` allocating an array of `N` `Zombie` objects in one call and initializing each name. | Dynamic arrays (`new[]` / `delete[]`) |
| `cpp01` | `ex02` | `program` | Prints the address and value of a `std::string` directly, through a pointer, and through a reference. | Pointers vs. references |
| `cpp01` | `ex03` | `program` | `Weapon`, `HumanA` (holds a `Weapon&`), and `HumanB` (holds a `Weapon*` set via `setWeapon`). | Reference vs. pointer members, initializer lists |
| `cpp01` | `ex04` | `program` | Reads `<filename>`, replaces all occurrences of `<string1>` with `<string2>` using `find`, `erase`, and `insert`, and writes `<filename>.replace`. | `std::ifstream` / `std::ofstream`, string search and mutation |
| `cpp01` | `ex05` | `program` | `Harl` class dispatching `DEBUG`, `INFO`, `WARNING`, and `ERROR` messages via an array of member function pointers. | Pointers to member functions |
| `cpp01` | `ex06` | `harlFilter` | Filters `Harl` log output from a requested severity level upward using a `switch` statement with intentional fallthrough. | `switch` fallthrough, CLI dispatch |
| `cpp02` | `ex00` | `program` | `Fixed` fixed-point class (8 fractional bits) with default constructor, copy constructor, copy assignment operator, destructor, and raw bit getters/setters. | Orthodox Canonical Form (Rule of Three) |
| `cpp02` | `ex01` | `program` | Extends `Fixed` with `int` and `float` constructors, `toInt()` / `toFloat()` conversions, and `operator<<`. | Fixed-point representation (Q24.8), constructor and stream overloading |
| `cpp02` | `ex02` | `program` | Extends `Fixed` with comparison (`<`, `>`, `<=`, `>=`, `==`, `!=`), arithmetic (`+`, `-`, `*`, `/`), pre/post `++`/`--`, and static `min`/`max` overloads. | Operator overloading, `const` and non-`const` static overloads |
| `cpp03` | `ex00` | `program` | `ClapTrap` class (10 HP, 10 energy, 0 attack damage) with `attack`, `takeDamage`, and `beRepaired`. | Class state management, canonical form |
| `cpp03` | `ex01` | `program` | `ScavTrap` derived publicly from `ClapTrap` (100 HP, 50 energy, 20 attack damage), overriding `attack` and adding `guardGate()`. | Single inheritance, `protected` access, constructor/destructor chaining |
| `cpp03` | `ex02` | `program` | `FragTrap` also derived from `ClapTrap` (100 HP, 100 energy, 30 attack damage), overriding `attack` and adding `highFivesGuys()`. | Multiple derived classes from a shared base |
| `cpp04` | `ex00` | `program` | `Animal`, `Dog`, and `Cat` (`virtual makeSound()` and `virtual ~Animal()`) contrasted with non-virtual `WrongAnimal` and `WrongCat`. | Subtype polymorphism, virtual dispatch, virtual destructors |
| `cpp04` | `ex01`, `ex02` | - | Stub `Makefile`s only; source files are not implemented yet. | - |

## Build and Run

### Requirements

- A C++98-compatible compiler available as `c++` (tested with Apple Clang 21 on macOS)
- GNU `make`

Every exercise has its own `Makefile` using the same compiler and flags:

```makefile
CXX = c++
CXXFLAGS = -std=c++98 -Wall -Wextra -Werror
```

Each `Makefile` provides `all`, `clean`, `fclean`, and `re` targets.

### Clone and Build

```bash
git clone https://github.com/Tuncayarda/CPP.git
cd CPP/cpp02/ex02
make
./program
```

Replace `cpp02/ex02` with any implemented exercise directory from `cpp00/ex00` through `cpp04/ex00`.

## Example Outputs

### Log Level Filtering (`cpp01/ex06`)

```
$ cd cpp01/ex06 && make && ./harlFilter WARNING
[ WARNING ]
I think I deserve to have some extra bacon for free. I’ve been coming for years whereas you started working here since last month.
[ ERROR ]
This is unacceptable! I want to speak to the manager now.
```

### Virtual vs. Non-Virtual Dispatch (`cpp04/ex00`)

```
$ cd cpp04/ex00 && make && ./program
Animal constructor called.
Animal constructor called.
Dog constructor called.
Animal constructor called.
Cat constructor called.
Meow.
Bark.
Animal sound.
Animal destructor called.
Dog destructor called.
Animal destructor called.
Cat destructor called.
Animal destructor called.

WrongAnimal constructor called.
WrongAnimal constructor called.
WrongCat constructor called.
WrongAnimal sound.
WrongAnimal sound.
WrongAnimal destructor called.
WrongAnimal destructor called.
```

## Known Limitations

- `cpp04/ex01` and `cpp04/ex02` only contain template `Makefile`s copied from `cpp03/ex00` and have no source files yet, so `make` fails in those two directories.
- In `cpp00/ex01`, once 8 contacts are stored, subsequent `ADD` commands overwrite index `0` instead of rotating through older slots.
- Several headers in `cpp01` through `cpp04` use `#pragma once`, which is a widely supported compiler extension rather than strict ISO C++98 include guards.
