## Resources
Everything on here helps me while developing Corvus, whether it's to improve existing code or adding a new feature, or any other reason

https://pkg.go.dev/math/big

https://stackoverflow.com/questions/32700999/pointer-arithmetic-in-go

## Future Notes
Notes to keep in mind while developing Corvus.
- all integer types (i8, i16... u32, u64, big) will all simply be 'int' in Python
- when compiling to Go, variables declared as 'big' will be arbitrarily sized with the big package
- Go technically has pointer arithmetic, but decide if Go is a wise output language for a low level language
- have print work like any other function, but print will be a reserved keyword and the print function cannot be overwritten