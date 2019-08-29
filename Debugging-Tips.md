# Debugging Tips

* See this page: [https://clang.llvm.org/hacking.html#debugging]

* You can use `llvm::outs()` to print stuff
  * You may need to `#include "llvm/Support/raw_ostream.h"` to be able to use
    `outs()`

* In order for gdb to work, you need to run `set follow-fork-mode child` in the
  gdb prompt. This is because clang forks a child process which does the actual
  compiling. I recommend having a file with all your gdb commands and then
  sourcing this file when you run gdb.
