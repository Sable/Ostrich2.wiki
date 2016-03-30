#Port MATLAB to C

## Timing

Usually, MATLAB uses tic/toc to measure the time of program execution.

```MATLAB
tic;
...
eclapsed = toc;
disp(eclapsed);
```

The corresponding functions in C can be replaced with xxx.

```c
#include <common.h>
...
stopwatch sw;
...
stopwatch_start(&sw);  // tic
...                    // main program
stopwatch_stop(&sw);   // toc
eclapsed_time = get_interval_by_sec(&sw); //double
```

The `implementation.json` should be configured as follows.

```json
    "libraries":[
        { "suite-root": "/implementations/c/common_rand.c" },
        { "suite-root": "/implementations/c/common.c" }
    ],
    "include-directories":[
        { "suite-root": "/implementations/c/" }
    ]
```

