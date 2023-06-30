## Welcome

Welcome to the Corvus wiki! Here we outline everything you need to know.

## Interoperability between languages

The languages implemented by Corvus vary in capabilities. A feature supported in one language may not be supported in another. Examples could be low-level memory operations, certain types, or even potential output languages. Limitations of interoperability are laid out below, but importing and calling code across these languages is intended to feel very natural and Corvus has been designed specifically for that purpose.

- Laevis - supports outputting to C
- Nymph - TBA
- Pica - supports outputting to Python, Go, and C

As an example, if any Laevis code is used, then C is the only possible output language. If Pica utilizes Laevis code, then the project must compile to C, losing the ability to run Pica with the Python interpreter.

The language also support different capabilities. Laevis can interact with low-level code and is weakly typed, so attempting to interact directly with memory reserved by Laevis using Pica won't always work. Pica can't even hold a pointer. This means all low-level operations must be implemented by Laevis, but can be called from Pica.