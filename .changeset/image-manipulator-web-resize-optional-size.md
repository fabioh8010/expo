---
'expo-image-manipulator': patch
---

[Web] Make `width` and `height` optional in `ImageManipulatorContext.resize()`, like on Android and iOS. Before, a project that type checks web code with `moduleSuffixes: [".web", ""]` got an error for `resize({ width: 256 })`.
