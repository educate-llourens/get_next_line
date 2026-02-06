*This project has been created as part of the 42 curriculum by Leandra Lourens*

# Description
Get Next Line (GNL) is a C function that reads a single line from a file descriptor. The primary goal is to implement efficient line-by-line file reading using low-level system calls while managing dynamic memory allocation. It processes text files or input streams one line at a time, stopping at newline characters (\n) and properly handling edge cases like empty files and EOF.

# Instructions
## Usage
To use the get_next_line function in your code:  
1. Place the get_next_line folder in your project directory.
2. Include this with your other library includes at the top of the file:
```bash
#include "path to get_next_line.h"
```

## Compilation
Compile the get_next_line.c and get_next_line_utils.c files with the rest of your project files.
```bash
cc project_main.c get_next_line_folder/get_next_line.c get_next_line_folder/get_next_line_utils.c -o program_name
```

# Resources
1. Manual pages for read()
2. https://www.codequoi.com/en/handling-a-file-by-its-descriptor-in-c/
3. https://stackoverflow.com/questions/35272463/c-get-next-line
4. https://medium.com/@beatrizbazaglia/get-next-line-3872eb3189e6
5. Perplexity LLM where I give it the role of a lecturer. It needs to answer my questions and guide me towards an answer without giving me the solution to the project.