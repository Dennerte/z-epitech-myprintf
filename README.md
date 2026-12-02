# My Printf

A custom C implementation of formatted output. It parses conversion specifiers, flags, width, precision, and length modifiers. Separate formatters handle strings, characters, integers in different bases, and floating-point values.

Completed as part of the Epitech Barcelona minor.

## Techniques covered

- Variadic argument handling and parsing of format flags, width, precision, and length modifiers.
- Numeric formatting and conversion to different bases.

## Build and run

From the repository root in a Linux shell, with Make and Clang installed:

```sh
make
cat > demo.c <<'EOF'
#include "my_printf.h"

int main(void)
{
    my_printf("Hello %s\n", "world");
    return 0;
}
EOF
clang -Iinclude demo.c -Llib/my -lmy -o demo
./demo
```

`make` builds the static library. The separate `demo.c` supplies the entry point.
