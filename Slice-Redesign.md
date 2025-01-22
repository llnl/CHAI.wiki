Currently, slicing a ManagedArray returns a ManagedArray.

Advantages: Single type to deal with. Current approach.

Disadvantages: Users can call methods to resize or free slices. The implementation has to do different things based on whether dealing with a slice or an actual array. CHAI has to make the choice of whether calling resize on a slice is a no-op (scary for users) or an exception (also annoying for users).

Recommended: Have a separate view type that doesn't have methods for resizing or freeing.