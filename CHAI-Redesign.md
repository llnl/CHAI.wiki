# Goals

- Avoid complicated sets of configuration variables
- Modularize code for supporting various memory models (host, device, pinned, pageable, copy-hiding)
- Make it possible to use multiple memory models within the same build
- Make it easy for a project to specify allocators to be used

# Allocators

Possible approaches include:

1. Use global state.
Advantages: Some projects already do this. Simple from CHAI's standpoint.
Disadvantages: Projects have to save the old global state at every entry point and then restore it. This may be non-trivial and error prone. Thread safety is a concern. If an allocator is switched out at the wrong time, the program will crash.

Due to the error prone nature of this approach, I think the global state should only be considered as a fallback option.

2. Provide an allocator at construction and/or allocation calls.
Advantages: Some projects already do this. It is explicit which allocator is being used. clang-query and possibly other tools could be used to detect if some call sites are missing the allocator argument. Flexible.
Disadvantages: Error prone, though checkable. Verbose. The array class has to store which allocator was used.
Implementation concerns: Should the array fall back to some default if no allocator is provided?

3. Build an allocator into the type.
Advantages: The project can create an alias for the array type with the allocator and then the allocator need not ever be mentioned again.
Disadvantages: Invasive change if the project is not already using an alias for the array type.