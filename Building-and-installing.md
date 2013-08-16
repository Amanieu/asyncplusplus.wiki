You need a C++11 compiler to build Async++. As of this writing, only GCC 4.7 and Clang 3.2 are known to work.

Async++ can be built as a static or shared library using the `build-{static,shared}-{gcc,clang}.sh` scripts.

To use it in a program, include `<async++.h>` and link with `libasync++`:
```
g++ -std=c++11 -pthread test.cpp -c -o test.o -I${LIBASYNC_PATH}/include
g++ -std=c++11 -pthread test.o -o test -L${LIBASYNC_PATH} -lasync++
```
This assumes you are using the shared library version of Async++. If you are using the static library, add `-DLIBASYNC_STATIC` to the first command.

You can control the number of threads spawned in the thread pool by setting the `LIBASYNC_NUM_THREADS` environment variable. By default `std::thread::hardware_concurrency()` is used, which is the number of core/hardware threads on the system.

