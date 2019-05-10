Al2o3 doesn't demand you use a particular style or even the implementations of the libraries do, however the library API should have a consistent look and feel. Each library being consistent makes it easy to pick up and use a new one, as in theory it has a similar feel to other al2o3 libraries.
However its not perfect, every now and again it has to break from convention to do a particular thing and that's okay as well.

Rules
1. Where possible shouldn't class with a library's users code. 
2. If there is an existing standard for types, use it.
3. Consistent case and naming
4. Consistent include paths, directories etc. 
5. By providing (in general) C headers and static libraries additional language are easy to add.

What that means
1. This means name-spacing everything, even in C which doesn't have native namespace facilities. In C++ and Rust native name-spacing will be used to ensure nothing classes. In C everything in a library is prefixed with the library name and underscore, to avoid classes. 
2. No custom defined typed for sized integers etc. we used stdint types.
3. Camel case for all functions, types etc. Any defines should be all caps. C namespace have a single underscore between namespace and the rest. Underscores shouldn't be used except for C namespaces.
4. Includes are always ```include "libraryname/includename.h"``` This stops namespace clashes between libraries and its explicit what each header came from. Platform dependent code is ```include "libraryname/platform/includename.h````. Native APIs (non wrapped libraries all live in a lib include folder.
5. Except in libraries without a C implementation at all, there will be a C header that other languages can translate and link to the static library. Even the C++ implementation are generally just wrapped C versions, this easy implementations and offers low cost movement between languages. C is the base interchange language.

Examples
```AL2O3_EXTERN_C size_t Os_FileSize(Os_FileHandle handle);``` is the prototype for a C FileSize function. The EXTERN_C is namespaced to the library (avoiding a clash with Windows), the function and FileHandle are namespaced to the Os library.
```namespace Os { size_t FileSize(FileHandle handle); }``` is the C++ equivalent.
