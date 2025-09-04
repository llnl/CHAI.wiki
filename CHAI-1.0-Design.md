# Old Design Issues
* Implementations for various memory models are tightly coupled, complicating maintenance and making changes difficult
* Some memory models cannot be used in the same build (e.g. copy hiding and single memory space models cannot be used together)
* Build time configuration of CHAI is complicated and varies significantly by platform

# New Design Goals
* Modularize implementations for different memory models so that maintenance, understanding, and change are easier
* Allow all supported memory models to be used in the same build
* Simplify build time configuration of CHAI (should be able to remove variables like CHAI_DISABLE_RM, CHAI_ENABLE_UM, CHAI_ENABLE_PINNED, CHAI_THIN_GPU_ALLOCATE)
* Maintain or improve performance. In particular, avoid inheritance in device and other performance critical code
* Leave the design space open for shared_ptr-like semantics and container semantics
* Leave the design space open for user customization

# Proposed Design

```
template <typename ElementType>
class ManagedArray {

private:
  T* m_data;
  size_t m_size;
  ArrayManager* m_manager;
};

