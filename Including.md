Everything in this library is contained in the `cppmidi.h` file. Before including it, a preprocessor variable must be defined so the implementation is also compiled. This variable should only be defined once per translation unit.

```cpp
#define CPP_MIDI_H_IMPL
#include <cppmidi.h>

// ...
```