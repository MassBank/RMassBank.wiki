# Coding
## Tidy coding
In the long-term, `RMassBank` should be refactorized to tidy code principles supporting the use of the `Tidyverse`. Old functions are rewritten during refactorization each on its time. New functions should be written based on `Tidyverse` principles and functions.

## Name conventions
### Variables
Variable names should be written in `snake_case` style. Legacy variables, in other cases (e.g. `CamelCase`), will be replaced during refactorization. Varibles must not be named as existing function names.

### Functions
Functions in `RMassBank` are traditionally named in `camelCase`. To avoid breaks on dependent code, function names are coded in `camelCase`.