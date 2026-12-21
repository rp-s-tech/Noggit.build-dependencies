# Noggit CMake modules

Noggit uses this repository as its `cmake` submodule for platform setup,
dependency discovery, packaging and revision generation. The revision
generator reads `VERSION` from the editor repository.

The `dependency-cmake-noggit` branch continues the original history from
`1aadc1e80f4478105232d790cf3b3ed3e97ba206`. Run
`git submodule update --init -- cmake` from Noggit to fetch its pinned
revision over SSH. Push changes here before updating the pin in Noggit.
