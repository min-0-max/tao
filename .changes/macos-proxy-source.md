---
"tao": patch
---

On macOS, a clone of `EventLoopProxy` shares the run loop source of the proxy it was cloned from instead of adding a source of its own to the main run loop, so a clone no longer wakes the main thread, and the end of the last clone removes the source from the main run loop instead of leaving it there.
