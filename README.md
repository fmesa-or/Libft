<div align="center">

# Libft

![Norminette](https://img.shields.io/badge/Norm-passing-brightgreen?style=flat-square) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![Makefile](https://img.shields.io/badge/Makefile-427819?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white) ![42 School](https://img.shields.io/badge/42-School-000000?style=flat-square)

*A comprehensive C utility library.*

</div>

---

## About the Project

Libft is a collection of useful C functions designed to replicate standard library functionality and extend it with additional utility functions. This library serves as a foundation for subsequent projects at 42 School and is designed to be extensible with new functions as needed.

## Requirements

- Compiler: `gcc`
- Flags: `-Wall -Wextra -Werror`
- OS: Linux / macOS
- Standard: C99 or later

## Installation and Usage

### Building

```bash
# Clone the repository
git clone https://github.com/usuario/Libft.git
cd Libft

# Compile the library
make

# Clean build artifacts
make clean

# Remove all generated files including the library
make fclean

# Rebuild everything
make re
```

### Using the Library

1. Include the header file in your program:
```c
#include "libft.h"
```

2. Compile your program with the libft library:
```bash
gcc -Wall -Wextra -Werror your_file.c -L. -lft -o your_program
```

Or if you need to specify the include path:
```bash
gcc -Wall -Wextra -Werror your_file.c -I. -L. -lft -o your_program
```

### Example

```c
#include "libft.h"

int main(void)
{
    int result = ft_atoi("124");
    char *str = ft_strdup("hello");
    ft_putstr_fd(str, 1);
    free(str);
    return (0);
}
```

## Implemented Functions

### Character Classification

- `ft_isalpha` - Check if character is alphabetic
- `ft_isdigit` - Check if character is a digit
- `ft_isalnum` - Check if character is alphanumeric
- `ft_isascii` - Check if character is ASCII
- `ft_isprint` - Check if character is printable
- `ft_isspace` - Check if character is whitespace

### Character Conversion

- `ft_tolower` - Convert character to lowercase
- `ft_toupper` - Convert character to uppercase

### String Functions

- `ft_strlen` - Get string length
- `ft_strchr` - Locate character in string
- `ft_strrchr` - Locate last occurrence of character
- `ft_strncmp` - Compare strings (up to n characters)
- `ft_strnstr` - Find substring in string
- `ft_strlcpy` - Copy string with size limit
- `ft_strlcat` - Concatenate strings with size limit
- `ft_strdup` - Duplicate string
- `ft_substr` - Extract substring
- `ft_strjoin` - Concatenate two strings
- `ft_strtrim` - Trim characters from string
- `ft_split` - Split string by delimiter
- `ft_strmapi` - Apply function to each character
- `ft_striteri` - Iterate and apply function to each character

### Memory Functions

- `ft_memset` - Fill memory with constant value
- `ft_bzero` - Clear memory
- `ft_memcpy` - Copy memory
- `ft_memmove` - Copy memory (handles overlaps)
- `ft_memchr` - Search for byte in memory
- `ft_memcmp` - Compare memory areas
- `ft_calloc` - Allocate and initialize memory

### Conversion Functions

- `ft_atoi` - Convert string to integer
- `ft_atod` - Convert string to double
- `ft_itoa` - Convert integer to string

### Output Functions

- `ft_putchar_fd` - Write character to file descriptor
- `ft_putstr_fd` - Write string to file descriptor
- `ft_putendl_fd` - Write string and newline to file descriptor
- `ft_putnbr_fd` - Write integer to file descriptor

### Bonus: Linked List Functions

- `ft_lstnew` - Create new list node
- `ft_lstadd_front` - Add node at beginning of list
- `ft_lstadd_back` - Add node at end of list
- `ft_lstsize` - Count nodes in list
- `ft_lstlast` - Get last node of list
- `ft_lstdelone` - Delete single list node
- `ft_lstclear` - Delete entire list
- `ft_lstiter` - Apply function to each node
- `ft_lstmap` - Apply function and create new list

## File Structure

```
.
├── Makefile              # Compilation rules
├── libft.h               # Header file with function declarations
├── README.md             # This file
└── src/
    ├── ft_*.c            # Implementation files
    └── ft_*_bonus.c      # Bonus linked list functions
```

## Compilation Notes

- All functions are compiled into a static library: `libft.a`
- The library follows the 42 School Norm standards
- All functions are reentrant and have no external dependencies
- Memory is managed with proper allocation and deallocation practices

## Testing

To test individual functions, you can create a test program:

```c
#include "libft.h"
#include <stdio.h>

int main(void)
{
    // Example: Test ft_strlen
    printf("Length: %zu\n", ft_strlen("hello"));
    
    // Example: Test ft_atoi
    printf("Number: %d\n", ft_atoi("42"));
    
    return (0);
}
```

Compile and run:
```bash
make
gcc -Wall -Wextra -Werror test.c libft.a -o test
./test
```

## Performance Considerations

- Functions are optimized for correctness and simplicity
- Use standard library functions for production code requiring specific optimizations
- Consider using valgrind for memory leak detection: `valgrind ./your_program`

---

<div align="center">
Made with ☕ at <a href="https://42malaga.com">42 Málaga</a>
</div>