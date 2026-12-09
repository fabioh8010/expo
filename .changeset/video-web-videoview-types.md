---
'expo-video': patch
---

[Web] Type the `VideoView` ref and accept the public `VideoPlayer` type in the `player` prop. Before, a project that type checks web code with `moduleSuffixes: [".web", ""]` got an error for `useRef<VideoView>()` and for a `VideoPlayer` passed to `<VideoView player={player} />`.
